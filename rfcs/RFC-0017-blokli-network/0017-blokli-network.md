# RFC-0017: blokli-network Distribution of Indexed Chain State

- **RFC Number:** 0017
- **Title:** blokli-network Distribution of Indexed Chain State
- **Status:** Raw
- **Author(s):** Jean Demeusy (@jeandemeusy)
- **Created:** 2026-12-22
- **Updated:** 2026-12-22
- **Version:** v0.1.0 (Raw)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md), [RFC-0003](../RFC-0003-hopr-overview/0003-hopr-overview.md),
  RFC-0015

## 1. Abstract

This RFC specifies **blokli-network**, a peer-to-peer protocol over which independent indexers of the HOPR smart contracts publish the state they
derive from the chain, and over which HOPR nodes consume it. A node accepts a piece of state only when a quorum of publishers, weighted by the trust
the node has given them, signed the same digest for it. No single indexer is trusted, and anyone can publish.

The RFC defines the published state and its canonical encoding, the signed messages, the three network functions the protocol relies on (broadcast of
live updates, request-response for snapshots and catch-up, and a directory for finding publishers), the rules publishers follow so that honest
publishers produce byte-identical output, and the rules consumers follow to accept, apply and trust what they receive. It is independent of the
transport, the directory and the indexer used to implement it: it states what each MUST provide, not how.

## 2. Motivation

A HOPR node needs chain state: accounts and their announcements, payment channels, Safes, ticket parameters and similar. Today it reads that state
from one indexer through that indexer's query interface. That indexer is a single point of failure and a single point of trust: if it is down, wrong
or malicious, the node cannot notice or switch.

Running an indexer on every node is not an option for light clients and costs every relay node an RPC endpoint and storage. Verifying every piece of
state against the chain on the node has the same cost. What remains is to spread trust: let many independent indexers publish what they derived, and
let a node accept only what enough of them agree on.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

General HOPR terminology is defined in [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). This document additionally defines:

- **HOPR network**: one deployment of the HOPR smart contracts on one chain. Several HOPR networks can share a chain.
- **Network id**: the identifier of a HOPR network (Section 4.1.1).
- **Indexer**: software that follows the smart contracts of one HOPR network and derives chain state from their logs.
- **Publisher**: an indexer that takes part in blokli-network and signs the state it derives. Identified by its publisher key.
- **Consumer**: a HOPR node (relay node or light client) that builds its view of chain state from blokli-network.
- **Publisher key**: a long-lived Ed25519 key [03] that signs attestations and publisher records. Trust is attached to it.
- **Endpoint**: the network identity under which a publisher is reached, as defined by the transport. It is distinct from the publisher key.
- **Derived state**: the latest version of each entity a node reads (Section 4.3), as derived from the logs of the HOPR contracts.
- **State entry**: one entity of derived state, identified by its state kind and entity key.
- **Published block**: a finalised block that holds at least one log of a published kind.
- **Block update**: the state entries a published block changed, after that block.
- **Block digest**: the hash of an encoded block update (Section 4.4).
- **Snapshot**: the full derived state at a finalised block, and its **state digest**.
- **Attestation**: a publisher's signature over a block or snapshot header and its digest.
- **Quorum**: for one digest, attestations from at least `k` distinct counting publishers.
- **Counting publisher**: a publisher a consumer currently trusts enough to count toward a quorum (Section 4.10).
- **Replica**: a consumer's copy of the derived state, built from a quorum snapshot and quorum block updates.
- **Network parameter**: a value every publisher of one HOPR network and protocol version MUST share (Section 4.12).
- `||` denotes concatenation. All integers are big-endian. `H` is Keccak-256 [04].

## 4. Specification

### 4.1 Overview

```mermaid
flowchart LR
    chain[("Chain")]
    subgraph P["Publishers"]
        p1["publisher A"]
        p2["publisher B"]
        p3["publisher C"]
    end
    subgraph C["Consumers"]
        n1["node 1"]
        n2["node 2"]
    end
    dir[("Publisher directory")]
    chain --> p1
    chain --> p2
    chain --> p3
    p1 -->|"record"| dir
    p2 -->|"record"| dir
    p3 -->|"record"| dir
    dir -->|"lookup"| n1
    dir -->|"lookup"| n2
    p1 -.->|"broadcast"| n1
    p2 -.->|"broadcast"| n1
    p2 -.->|"broadcast"| n2
    p3 -.->|"request-response"| n2
```

Each publisher derives state from the chain on its own. For every finalised block that changed published state, it builds a block update, signs its
digest and broadcasts it. At fixed block intervals it also takes a snapshot and broadcasts its attestation. Publishers serve snapshots and past
updates on request, and publish a signed record of themselves in a directory so that consumers can find them.

A consumer finds publishers in the directory, installs a snapshot whose digest reached quorum, then applies block updates in order, each once its
digest reaches quorum. It decides on its own which publishers count.

A node reads the state of its own Safe on request: it asks several publishers to read it from the chain at a block it names, and accepts the values
once `k` of them signed the same ones (Section 4.11). Submitting transactions and reading balances and transaction counts are out of scope.

#### 4.1.1 HOPR networks

A publisher derives the state of exactly one HOPR network, and a consumer follows exactly one. A HOPR network is identified by its network id:

```text
network_id = H("blokli-network/network" || chain_id || token || xhopr_token || channels || announcements
               || node_safe_registry || node_safe_migration || node_stake_factory || module_implementation
               || ticket_price_oracle || winning_probability_oracle || service_registry)
```

`chain_id` is a `u64`; each contract is its 20-byte address, or 20 zero bytes for a contract the deployment does not have. Publishers and consumers
compute the network id from the chain id and contract addresses they are configured with; it is never taken from the network.

The network id replaces the chain id wherever this RFC separates or signs data per chain: broadcast channels, request-response protocols, directory
keys and every signed message. Two deployments on one chain therefore never mix, and a deployment that changes any of its contracts is a new HOPR
network.

### 4.2 Requirements on the network layer

The protocol relies on three functions. Any transport and directory that provide them MAY be used; this RFC does not mandate one.

- **Broadcast.** A publisher can send a message to every participant of one HOPR network and protocol version, without knowing them. Delivery is best
  effort: messages MAY be lost, delayed, duplicated or reordered. The broadcast layer MAY have a message size limit; Section 4.6 states what a
  publisher does above it.
- **Request-response.** A consumer can send a request to a given publisher endpoint and receive its response. The connection MUST authenticate the
  endpoint and SHOULD be encrypted. A consumer MUST be able to reach a publisher it found in the directory without relying on a service outside
  blokli-network: the directory, or the publisher's record, carries what is needed to reach the publisher, either directly or through a relay.
  Additional address services MAY be used.
- **Directory.** A publisher can publish a signed record under a shared key, and anyone can retrieve the records stored under that key. Many
  publishers write under the same key. Section 4.8 states the directory's required properties.

Requirements on every function:

- Each HOPR network and protocol version MUST use separate broadcast channels, request-response protocols and directory keys, so that publishers of
  different versions never count toward the same quorum.
- Receivers MUST cap a message's size before decoding it.
- Trust MUST NOT depend on the network layer. A consumer accepts a message for the publisher signatures it carries, never for the peer or path that
  delivered it.

### 4.3 Published state

Publishers publish derived state, not raw logs: the entities a node reads, in their latest version per block.

| Tag | State kind                     | Entity key    | Content                                                                    |
| --- | ------------------------------ | ------------- | -------------------------------------------------------------------------- |
| 1   | Account                        | chain address | packet key, key id, latest announced multiaddress, Safe                    |
| 2   | Channel                        | channel id    | balance, status, ticket index, epoch, closure time                         |
| 3   | Safe registration              | node address  | registered Safe, or none                                                   |
| 4   | Ticket parameters              | (single)      | ticket price, winning probability                                          |
| 5   | Key binding fee                | (single)      | fee                                                                        |
| 6   | Service type                   | type id       | service type definition                                                    |
| 7   | Service entry                  | entry id      | service entry, removed on deregistration                                   |
| 8   | Service registry configuration | (single)      | configuration                                                              |
| 9   | Redeemed statistics            | (node, Safe)  | redeemed ticket count and value                                            |
| 10  | Domain separators              | (single)      | domain separators of the channels, ledger and node Safe registry contracts |

A state kind MUST be published only if every publisher derives it from finalised chain data alone, so that honest publishers agree. Contract addresses
are not published: they define the HOPR network (Section 4.1.1). Network settings such as finality do not meet this rule and are not published either
(Section 10). A Safe's module, owners, threshold and token allowance are not published either: a node reads them on request (Section 4.11).

Rules for every state kind:

- Values MUST be encoded in their on-chain form where one exists: balances as 32-byte integers, the winning probability as its 7-byte on-chain
  encoding, times as whole seconds since the UNIX epoch, multiaddresses in their binary form.
- An account carries at most one multiaddress, its latest announcement. When announcements of one node fall in the same block, the one with the
  highest log position wins. A multiaddress longer than `MAX_MULTIADDRESS_LEN` MUST be published as not announced: anyone can announce one, and
  failing the block would stop every publisher.
- Key ids MUST come from the on-chain key binding.

### 4.4 Canonical encoding and digests

Two honest publishers of the same HOPR network and protocol version MUST produce byte-identical block updates and snapshots.

- Every entry has exactly one encoding: fixed-width big-endian integers, `u32` length prefixes for variable fields, a one-byte presence tag (`0`
  absent, `1` present) for optional fields, no maps.
- Entries are sorted by state kind tag, then entity key, with no duplicates.
- Decoders MUST reject anything else: unsorted or duplicate entries, unknown tags, presence bytes other than 0 or 1, counts over their limits,
  trailing bytes. Decoding and re-encoding therefore returns the same bytes.
- A publisher MUST NOT sign an entry that does not decode back to itself.

Block update:

```text
BlockUpdate {
  version        : u16,
    network_id     : [u8; 32],
  block_number   : u64,
  block_hash     : [u8; 32],
  previous_block : optional u64,   // last earlier published block
  entries        : u32 count, StateEntry[count]
}
block_digest = H("blokli-network/block-update" || encode(BlockUpdate))
```

Snapshot: the sorted, encoded entries of the full state at block `M`, with the last published block whose update it includes. Its state digest is
`H("blokli-network/snapshot" || encode(snapshot))`.

The per-kind layouts of `StateEntry` are listed in Appendix A (to be written).

### 4.5 Signed messages

Every signed message MUST use its own domain separator, prefixed by its length, so that a signature over one kind of message cannot be replayed as
another. The protocol version is a `u16`, currently `1`, and is part of every signed message.

- **BlockAttestation**: network id, block number, block hash, previous block, block digest, publisher key, signature over all other fields with domain
  `blokli-network/block-attestation`. Two valid attestations of one publisher for one block number that differ in any field prove that it signed two
  states for one block.
- **SignedBlockUpdate**: an attestation followed by the encoded block update. A receiver MUST check the signature and that the update matches the
  attestation's header and digest.
- **SnapshotAttestation**: network id, snapshot block, last included block, entry count, state digest, publisher key, signature, domain
  `blokli-network/snapshot-attestation`.
- **PublisherRecord**: publisher key, endpoint and how to reach it, supported protocol versions, network id, sequence, issue time, time to live,
  signed by the publisher key with domain `blokli-network/publisher-record`. When the transport has its own endpoint key, the record MUST also be
  signed by it, so that both keys agree to the binding.
- **SafeRead**: network id, block, Safe address, module, owners and threshold, token allowance, publisher key, signature, domain
  `blokli-network/safe-read`. Two different SafeReads of one publisher for one Safe and block are not evidence of misbehaviour: a contract can behave
  differently on different execution clients.
- **BroadcastMessage**: a one-byte tag, then a SignedBlockUpdate, a BlockAttestation alone, or a SnapshotAttestation.

### 4.6 Broadcast

- A publisher MUST broadcast one message per published block it signs, and one per snapshot it attests.
- When a SignedBlockUpdate exceeds the broadcast size limit, the publisher MUST broadcast the attestation alone; consumers fetch the update by
  request. The attestation still counts toward a quorum.
- Broadcast layers may forward messages before anyone verifies them, so invalid messages cost bandwidth but MUST never be accepted.

### 4.7 Requests

- `GetSnapshotAttestations`: the attestations of the snapshots the publisher serves, newest first.
- `GetSnapshot(block)`: the snapshot at `block`.
- `GetUpdates(after_block)`: the signed block updates after `after_block`, in order, up to a bound. Updates name their previous block, so the consumer
  asks again from the last one received.
- `GetSafeState(safe, block)`: a SafeRead of `safe` at `block`, or `NotFound` when the publisher does not serve that Safe or block (Section 4.11).

Responses are the requested data, `NotFound` (older than what the publisher keeps, or after a gap in what it published), `NotYet` (a block the
publisher has not reached), or `Busy`. A publisher SHOULD keep its two newest snapshots and every update since the older one, and MUST bound the load
one peer can cause. A consumer MUST check a snapshot's entry count against its attestation before decoding the entries, and the snapshot's digest
against a digest with quorum.

### 4.8 Publisher directory

Publishers publish their PublisherRecord under the publisher-list key `H("blokli-network/publishers" || network_id || version)`. The directory MUST:

- accept a record only if its signatures are valid, and only from the publisher or endpoint it names;
- keep at most one live record per publisher, replacing it only with a strictly higher sequence;
- drop records after their time to live;
- return the records it holds under a key, bounded in number, without letting one network source crowd out the others.

A publisher MUST refresh its record before half its lifetime has passed. A consumer SHOULD retrieve the list from several directory participants and
merge it with publishers it already knows, since a directory participant can hide records but cannot forge them.

A Kademlia distributed hash table [02] run by publishers is one way to provide the directory; draft RFC-0015 is a reference for such a directory,
without the parts that only serve anonymity.

### 4.9 Publisher rules

- A publisher MUST sign only finalised blocks, and MUST derive state only from blocks that are final.
- A block is published when it holds at least one log of a published kind. Its update carries the state, after the block, of every entity those logs
  touch. Its previous block is the last earlier block with such a log, as recorded in the chain, not in what the publisher published before.
- A publisher MUST NOT sign a partial update: if it cannot derive the full state of a block, it MUST skip the block. A skipped block still counts as
  the previous block of the next update.
- A publisher MUST take a snapshot at every block that is a multiple of `SNAPSHOT_INTERVAL` once synchronised, from the state at that block.
- A publisher MUST NOT sign an update or a snapshot unless it holds every log the previous-block rule depends on. A publisher that was stopped or
  resynchronised MUST NOT sign before the first published block it derived since then, unless there is none.
- A publisher SHOULD bound the time it spends deriving a block or a snapshot, and skip it past that bound.

### 4.10 Consumer rules

How state travels (block updates, snapshots, requests and the directory) is separate from why a consumer accepts it. This section defines acceptance
by a quorum of publisher signatures. A later version MAY add other acceptance rules, such as a proof of the state against a state root committed on a
chain the consumer can verify, without changing the encoding, the digests or the messages that carry the state.

Quorum:

- A consumer sets `k >= 1`. It counts attestations per (publisher key, digest), never per message, and only from counting publishers.
- A snapshot MAY be fetched from any publisher that signed it; it is installed only if its digest has quorum. A consumer MUST NOT install a snapshot
  older than its replica.
- A block update is applied only when its digest has quorum and its previous block is the last block the replica applied. A gap is filled by request;
  when it cannot be filled, the consumer starts again from a newer snapshot.
- Two digests with quorum for one block, or a quorum update that disagrees with the replica's history, MUST halt the replica and mark it unhealthy.
- A SafeRead is accepted only when `k` counting publishers signed the same values for the same Safe and block. A publisher that signed two different
  SafeReads for one Safe and block is ignored for that read; this MUST NOT count as a conflict.

Which publishers count is the consumer's policy, kept locally and never exchanged. A policy MUST meet these requirements:

- A publisher the consumer has not observed MUST NOT count, unless the operator configured it explicitly. A consumer that cannot reach `k` counting
  publishers MUST NOT accept state.
- A publisher that signs a digest conflicting with an accepted one MUST stop counting. Conflicting attestations SHOULD be kept as evidence.
- Publishers that do not count yet MAY support digests that counting publishers proposed, but MUST NOT be able to grow the consumer's vote tables
  without bound.
- All vote and trust state MUST be bounded.

A RECOMMENDED policy: publishers start below a threshold, gain one point for each accepted block they agreed with, lose one for each they missed after
a grace period, and fall far below the threshold on a conflict; operators pin trusted publishers at a fixed score.

Health: lag behind the newest attested block, number of counting publishers, and whether the last block reached quorum.

### 4.11 Safe reads on request

A node needs the module, owners, threshold and token allowance of its own Safe, at start and rarely after. The index does not hold them at a given
block, so they are read from the chain when a node asks:

1. The node picks a block `B` its replica applied, which is finalised, and sends `GetSafeState(safe, B)` to several counting publishers.
2. Each publisher reads the Safe from the chain at `B` and answers with a SafeRead signed by its publisher key, or `NotYet` if it has not reached `B`.
3. The node accepts the values once `k` counting publishers signed the same ones.

Rules for publishers:

- Every call of a read MUST be executed at `B` from the zero address at gas price 0, so that its outcome does not depend on the execution client's
  defaults.
- A call the chain answers with a revert, or with data that does not decode, MUST be answered as unknown for that field, since every reader of `B`
  sees the same. Any other failure MUST NOT be signed.
- Anyone can register a contract as a node Safe, so a read runs code an attacker controls. The calls of one Safe's read MUST share a fixed budget of
  `SAFE_READ_GAS`, never shared with another Safe, with bounded response sizes, so that its outcome is the same for every publisher and a misbehaving
  contract only fails reads of itself.
- The module is the first of the first `SAFE_MODULE_SCAN` enabled modules that reports being the HOPR node management module. Owners are answered
  sorted, and as unknown beyond `MAX_SAFE_OWNERS`.
- A publisher MUST bound the reads one peer can cause, both in number and in concurrency, and MUST NOT let reads delay its derivation of published
  state. It MAY cache answers per (Safe, block), and MAY answer `NotFound` for Safes it does not know and for blocks far below the last block it
  derived.

Reads never enter block updates or snapshots, so they cannot stall publishing.

### 4.12 Network parameters

Publishers of one HOPR network and protocol version MUST share these values, since they determine what is signed:

| Parameter                                 | Value      |
| ----------------------------------------- | ---------- |
| `PROTOCOL_VERSION`                        | 1          |
| `MAX_MULTIADDRESS_LEN`                    | 512 bytes  |
| `SNAPSHOT_INTERVAL`                       | 720 blocks |
| `SAFE_READ_GAS`                           | to be set  |
| `SAFE_MODULE_SCAN`                        | 16         |
| `MAX_SAFE_OWNERS`                         | 16         |
| Encoding limits (entries per update, ...) | Appendix A |

Everything else (message size limits, retention, request bounds, timeouts, directory sizes, scoring constants) is an implementation choice that does
not affect agreement.

## 5. Design Considerations

### 5.1 Derived state, not logs

Publishing raw logs would leave every consumer to run the derivation, and derived values depend on more than logs (key bindings, ordering rules).
Publishing derived state keeps consumers small and makes the digest cover exactly what the node reads. The cost is that every rule of derivation
becomes part of the protocol: any difference between indexers that changes a derived value splits honest publishers.

### 5.2 Finalised blocks only

A digest is comparable across publishers only if they describe the same block. Publishers following the chain at different depths, or revisiting
blocks after a reorganisation, would sign different states. Signing only finalised blocks fixes the block hash and makes the state comparable; the
consumer's view lags the chain head by the finality delay.

### 5.3 No verification against the chain

Consumers trust a weighted quorum, not an RPC endpoint. Verifying state on the node would need an RPC endpoint or a light client, which this design
avoids for light clients. Security therefore rests on the independence of publishers and on each consumer's policy.

### 5.4 Network independence

Trust comes only from publisher signatures over canonical bytes, so the protocol needs no guarantee from the network beyond best-effort delivery and
authenticated request-response. Implementations can choose their transport and directory, and change them, without changing what is signed.
Interoperability between implementations requires agreeing on a transport binding; such bindings are specified separately (Section 10).

## 6. Compatibility

- The protocol adds a way to read chain state; it does not change the contracts or existing indexer interfaces.
- Any change to the encoding, the digest rules, the set of state kinds or a network parameter requires a new protocol version.

## 7. Security Considerations

- **Lying publishers.** A wrong digest is accepted only if `k` counting publishers sign it. With `k > 1` and publishers from different operators, one
  compromised publisher cannot change a consumer's state; a conflict halts the replica rather than applying either side.
- **Sybil publishers.** Publisher keys cost nothing. Trust earned by agreeing with accepted digests does not resist Sybils that echo honest digests
  and later collude. Explicitly configured publishers bound this at start; what trust is ultimately anchored to is open (Section 10).
- **Mixing HOPR networks.** Every signed message and every channel is bound to the network id, so an attestation for one deployment cannot count
  toward another, even on the same chain, and a misconfigured publisher simply forms its own network.
- **Misleading addresses.** Addresses learned from the directory are hints: the connection authenticates the endpoint, so a wrong address fails to
  connect but cannot impersonate a publisher. An implementation SHOULD only follow relay addresses it trusts, so that a participant cannot make others
  connect to arbitrary hosts.
- **Hidden publishers.** A directory participant can hide records, not forge them. Retrieving from several participants and merging with known
  publishers limits this.
- **Resource exhaustion.** Messages are capped before decoding; vote, trust, record and request state is bounded; request load per peer is bounded.
- **Attacker-controlled contracts.** Anyone can deploy contracts that emit HOPR logs or register as node Safes. Derivation does not read contracts,
  and Safe reads are bounded per Safe (Section 4.11), so one such contract can fail only reads of itself.
- **Equivocation.** Two signed attestations of one publisher for one block are proof that it signed two states. They do not prove malice: a bug fixed
  within one protocol version can produce them.

## 8. Drawbacks

- Every rule of derivation is protocol: indexer changes that alter derived values need a protocol version.
- Consumers see state only after finality and quorum, while values read elsewhere (balances) may be current. A node must wait for its replica to reach
  the block of its own transaction before relying on the state the transaction changed.
- When every publisher skips the same block, no update fills the gap and consumers wait for the next snapshot.
- Nodes still need another source for transactions and values that are not derived state.

## 9. Alternatives

- **One trusted indexer per node**: a single point of failure and trust.
- **An indexer inside every relay node**, serving light clients: costs every relay node an RPC endpoint and storage, and light clients still trust
  whichever relay they ask.
- **Raw logs with proofs** against block headers: consumers verify instead of trusting a quorum, but must run the derivation and follow headers.

## 10. Unresolved Questions

- What trust is anchored to: configured publishers, stake, or proof of independent derivation.
- Default values of `k` and of the recommended policy.
- Whether honest conflicting attestations (a bug fix) should be forgiven.
- The value of `SAFE_READ_GAS`, and whether Safe reads are limited to standard Safe proxies with a known singleton.
- Serving network settings (finality, closure grace period) as published state or as signed reads. Contract addresses stay configuration, since they
  define the network id.
- How a consumer learns the contract addresses of its HOPR network, and whether publishers should advertise the network ids they serve.
- The transport bindings that make implementations interoperate, and whether they belong in this RFC or a companion.
- Whether publisher identities are ever bound to on-chain identities.

## 11. Future Work

- Indexers that serve network state while their own derivation catches up, and publish only once it matches the quorum.
- Removing the remaining dependency on another source for balances and transaction counts.
- Chunked snapshot transfers once the state grows.
- Verifiable acceptance: accepting block updates, snapshots and Safe state through proofs against a committed state root, for example when HOPR's
  contracts run on a rollup whose state the consumer can check, in place of or next to the publisher quorum.

## 12. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Maymounkov, P., & Mazières, D. (2002).
[Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf). _IPTPS
2002_, 53-65.

[03] Josefsson, S., & Liusvaara, I. (2017). [Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032.html). _IETF
RFC 8032_.

[04] Bertoni, G., Daemen, J., Peeters, M., & Van Assche, G. (2011). [The Keccak reference](https://keccak.team/files/Keccak-reference-3.0.pdf).
_Version 3.0_.
