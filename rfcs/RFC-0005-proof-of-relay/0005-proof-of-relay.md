# RFC-0005: Proof of Relay

- **RFC Number:** 0005
- **Title:** Proof of Relay
- **Status:** Finalised
- **Author(s):** Lukas Pohanka (@NumberFour8), Qianchen Yu (@QYuQianchen)
- **Created:** 2025-04-02
- **Updated:** 2026-12-27
- **Version:** v2.0.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md),
  [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)

## 1. Abstract

This RFC describes the structures and protocol for establishing a Proof of Relay (PoR) for HOPR packets sent between two peers via a relay node. The
PoR mechanism provides cryptographic proof that a relay node has delivered a packet to the next hop, which can then be used to claim payment for the
relay service. This solves the fundamental challenge of incentivising relay nodes in a trustless manner whilst preserving sender anonymity.

## 2. Motivation

When a sender A sends a packet to C via relay B:

1. B can claim payment only after C acknowledges the packet (proof of relay).
2. B claims the payment from the payment channel A -> B.
3. A MAY verify B's acknowledgement as a signal that B received the packet (Section 5.5.3).
4. The identity of A remains hidden from C.

Payment is conditional on relaying, so neither party has to trust the other.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series. References to "HOPR packets" or "mixnet packets" refer to a particular structure (`HOPR_Packet`)
defined in [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md).

In addition, this document defines the following proof-of-relay-specific terms:

- **Channel** (or **Payment channel**): a unidirectional relation between two parties (source node and destination node) that holds a monetary
  balance. The source can pay out funds to the destination when certain conditions are met (specifically, when valid proof-of-relay tickets are
  presented).
- **Ticket**: a cryptographic structure that enables probabilistic fund transfer within a payment channel. Tickets contain challenges that must be
  solved by the relay node to prove packet delivery.
- **DomainSeparator**: a unique identifier that binds cryptographic signatures to a specific execution context (contract address, chain ID, etc.) to
  prevent replay attacks across different domains where the channel ledger may be deployed.
- **Notice period (T_closure)**: the minimum elapsed time required for an outgoing channel to transition from the `PENDING_TO_CLOSE` state to the
  `CLOSED` state. This period allows relay nodes to claim pending rewards before channel closure.
- **Chain key**: a node's key pair on the curve `E`, used for channels and tickets.
- **Address**: the last 20 bytes of `H(X || Y)`, where `X || Y` are the big-endian coordinates of a chain public key.
- **Packet key**: a node's key pair from [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md), used for packet routing and to
  sign acknowledgements.
- **Channel ledger**: the on-chain contract (`HoprChannels`) that holds the channels and redeems tickets.
- **Ticket price**: the network-wide price of relaying one packet, in wei, read from `currentTicketPrice()` of the `HoprTicketPriceOracle` contract.
- **Minimum winning probability**: the network-wide lowest accepted ticket winning probability, read as an encoded `u56` from `currentWinProb()` of
  the `HoprWinningProbabilityOracle` contract.

The above terms are formally defined in the following sections.

### 3.1. Cryptographic and security parameters

This document uses certain cryptographic and mathematical terms. A security parameter `L` is defined, and corresponding cryptographic primitives are
instantiated to achieve this security level.

The security parameter `L` SHALL NOT be less than 2^128, meaning the chosen cryptographic primitive instantiations SHALL provide at least 128 bits of
security against known attacks.

The following cryptographic primitives are required:

- **EC group**: a specific elliptic curve `E` group over a finite field, where the computational Diffie-Hellman problem has hardness at least equal to
  the security parameter `L`. Field elements are denoted using lowercase letters, whilst elliptic curve points (EC points) are denoted using uppercase
  letters.
- **MUL(a,B)**: scalar multiplication of an EC point `B` by a scalar `a` from the corresponding finite field.
- **ADD(A,B)**: addition of two EC points `A` and `B` on the elliptic curve.
- **Public key**: a non-identity EC group element of large order, used to identify a node and establish shared secrets.
- **Private key**: a scalar from the finite field of the chosen EC group, corresponding to a public key. Must be kept secret.
- **Hash `H(x)`**: a cryptographic hash function taking an input of any size and returning a fixed-length output. The security of `H` against
  preimage, collision, and second-preimage attacks SHALL be at least `L` bits.
- **Verifiable random function (VRF)**: a function that produces a pseudo-random value along with a proof of correct computation. The output is
  publicly verifiable but cannot be forged or precomputed without the secret key.

Nodes and clients MUST implement handling for each of the above to ensure compliance and fault tolerance within the HOPR PoR protocol.

The concrete choices of the above cryptographic primitives for this version are given in Appendix 1.

## 4. Payment channels

Payment channels let nodes pay for relayed packets without a blockchain transaction per packet.

Keys:

- Each node has a packet key pair and a chain key pair.
- Channels and tickets use chain keys and addresses; packets and acknowledgements use packet keys.
- A node's packet key is bound to its address on-chain. Nodes MUST resolve a peer's address from its packet key through this binding.

Channels:

- Node A opens a unidirectional channel A -> B by depositing funds on-chain; funds flow only from A to B.
- There MUST NOT be more than one channel between A and B in a given direction. Channels A -> B and B -> A MAY exist simultaneously.
- The channel ID of A -> B is `channel_id = H(addr_A || addr_B)`, where `addr_A` and `addr_B` are the 20-byte addresses of A and B. The order is
  source first.

`ChannelStatus` values:

| Status             | Code |
| ------------------ | ---- |
| `CLOSED`           | 0    |
| `OPEN`             | 1    |
| `PENDING_TO_CLOSE` | 2    |

The `channel` structure MUST contain at least the following fields:

```
Channel {
	source: Address,          // 20 bytes
	destination: Address,     // 20 bytes
	balance: u96,
	ticket_index: u48,
	closure_time: u32,
	channel_epoch: u24,
	status: ChannelStatus
}
```

- `ticket_index`: the lowest index a ticket in this channel can still be redeemed with.
- `closure_time`: block timestamp (seconds) after which the closure can be finalised; 0 unless the status is `PENDING_TO_CLOSE`.
- `channel_epoch`: non-zero once the channel has been opened.

The fixed‑length byte string returned by the channel ID function is called `ChannelId`.

### 4.1. Payment channel life-cycle

Funding:

- A channel A -> B MUST always be initiated by A.
- Each deposit MUST be at least `MIN_USED_BALANCE` and at most `MAX_USED_BALANCE` (anti-spam).
- Funding a `PENDING_TO_CLOSE` channel MUST fail.
- Funding an `OPEN` channel adds the deposit to `balance`.
- Funding a `CLOSED` (or never opened) channel adds the deposit, sets `status` to `OPEN`, increments `channel_epoch` by 1 and sets `ticket_index`
  to 0. A new channel thus starts with `channel_epoch` 1 and `ticket_index` 0.

In the `OPEN` state, A MAY send packets via B, and B MAY redeem tickets issued by A (Section 6.2).

Closure:

- A MAY initiate closure of an `OPEN` or `PENDING_TO_CLOSE` channel: `status` becomes `PENDING_TO_CLOSE` and `closure_time` becomes the current block
  timestamp plus `T_closure`. Initiating again restarts the notice period.
- In `PENDING_TO_CLOSE`, A MUST NOT issue new multi-hop tickets in the channel; B MAY still redeem tickets.
- A MAY finalise the closure only in `PENDING_TO_CLOSE` and only once `closure_time` is earlier than the current block timestamp.
- B MAY close the channel A -> B at any time while it is not `CLOSED`. B SHOULD redeem its tickets first: tickets unredeemed at closure are lost.
- Closing (by finalisation or by B) sets `status` to `CLOSED`, `balance` to 0 (returned to A), `ticket_index` to 0 and `closure_time` to 0.
  `channel_epoch` is unchanged.
- `T_closure` MUST be measured in block timestamps, and both parties MUST derive it from the same source.
- Every state change MUST be observable by both A and B.

## 5. Tickets

Tickets are created by the packet sender for the first hop and by each relay for the next hop.

Their creation MAY happen at the same time as the HOPR packet, or MAY be precomputed in advance when usage of a certain path is known beforehand.

A ticket:

1. MUST be tied (via a cryptographic challenge) to a single HOPR packet (from
   [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md))
2. the cryptographic challenge MUST be solvable by the ticket recipient (`B`) once it delivers the corresponding HOPR packet to `C`
3. the solution of the cryptographic challenge MAY unlock a reward for ticket's recipient `B` at expense of `A`
4. MUST NOT contain information about packet's destination (`C`)

### 5.1. Ticket structure encoding

The ticket is 132 bytes, its fields in this order:

```
Ticket {
	counterparty: Address,       // 20 bytes, address of the ticket recipient
	amount: u96,                 // 12 bytes, in wei
	index: u48,                  // 6 bytes
	channel_epoch: u24,          // 3 bytes
	encoded_win_prob: u56,       // 7 bytes
	challenge: ECPoint,          // 20 bytes
	signature: ECDSASignature    // 64 bytes
}
```

- All multi-byte unsigned integers MUST use big-endian encoding.
- The ticket carries no channel ID. A relay MUST compute `channel_id = H(addr_issuer || counterparty)`, where `addr_issuer` is the address of the
  expected issuer.
- A relay MUST reject a ticket with `amount` >= 10^25.
- `ECPoint` is a unique, one-way 20-byte encoding of a point on `E` (Appendix 1).

The signature MUST be an ECDSA signature on `E` by the issuer's chain key, in the ERC-2098 compact encoding [05]: `r` and `s` are big-endian and the
public key recovery bit is stored in the most significant bit of `s`.

```
ECDSASignature {
	r: u256
	s: u256
}
```

The signature MUST be computed over the EIP-712 [04] style hash `H_ticket`, using the `domainSeparator` (`dst`, Appendix 3):

```
H_1 = H(channel_id || amount || index || channel_epoch || encoded_win_prob || challenge)
H_2 = H(0xeb13eb11 || 0x00 * 28 || H_1)
H_ticket = H(0x1901 || dst || H_2)
```

- The fields in `H_1` use the encodings of the ticket; the input is 80 bytes.
- `0xeb13eb11` is the selector of the channel ledger's `redeemTicket` function.

### 5.2. Construction of Proof-of-Relay (PoR) secrets

Notation:

- The path is the sender `S` followed by `N_1, …, N_n`. `N_n` is the destination; `N_1, …, N_{n-1}` are relays.
- `n` MUST be between 1 and 4 (at most 3 relays). `n = 1` is a 0-hop packet.
- `SharedSecret_i` is the secret `S` shares with `N_i` (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).
- For a return path, the SURB creator computes these values and the SURB carries `ProofOfRelayValues`; the node that uses the SURB acts as `S` in
  Section 5.3.

Structures:

```
ProofOfRelayValues {         // 54 bytes
	path_len: u8,            // n
	hint: RawECPoint,        // 33 bytes, hint_1
	challenge: ECPoint       // 20 bytes, challenge_1
}

ProofOfRelayString_i {       // 53 bytes, for 1 <= i <= n-1
	challenge: ECPoint,      // 20 bytes, challenge_{i+1}
	hint: RawECPoint         // 33 bytes, hint_{i+1}
}
```

- `RawECPoint` is the compressed encoding of a point on `E` (Appendix 1).
- `S` places `ProofOfRelayString_i` in the routing header for `N_i` (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).
- `path_len` sets the value of the first ticket (Section 5.3).

#### 5.2.1. Creation of Proof of Relay strings and values

`HS(secret, tag)` is the hash-to-field function of Appendix 1. For each `i` from 1 to `n`:

1. `own_i = HS(SharedSecret_i, "HASH_KEY_OWN_KEY")`
2. `ack_i = HS(SharedSecret_i, "HASH_KEY_ACK_KEY")`
3. `hint_i = MUL(ack_i, G)`
4. `challenge_i = MUL(own_i + ack_{i+1}, G)` encoded as `ECPoint` for `i < n`; `challenge_n` is any 20 bytes and MAY be random.

Then `ProofOfRelayValues = (n, hint_1, challenge_1)` and `ProofOfRelayString_i = (challenge_{i+1}, hint_{i+1})` for `1 <= i <= n-1`.

- The ticket for `N_i` carries `challenge_i`. `N_i` solves it with `own_i` and with `ack_{i+1}`, which `N_{i+1}` returns in its acknowledgement.
- `S` uses `hint_1` to check the acknowledgement of `N_1` (Section 5.5.3).

### 5.3. Ticket creation

Let `N_j` be the ticket recipient and `N_{j-1}` its creator (`N_0 = S`). The creator MUST sign every ticket with its chain key (Section 5.1). The
complete ticket becomes the `ticket` field of the `HOPR_Packet` (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).

#### Multi-hop ticket: for `j` < `n`

The channel from the creator to `N_j` MUST exist and be `OPEN`.

1. `counterparty` MUST be the address of `N_j`.
2. `amount` SHOULD be `floor(ticket_price / win_prob) * (n - j)` and MUST NOT exceed the channel's `balance`. `win_prob` is the ticket's winning
   probability truncated to 52 bits: `m / 2^52` with `m = (encoded_win_prob + 1) >> 4` (Section 6.1).
3. `index` MUST be at least the channel's `ticket_index` and MUST be unique within the channel and `channel_epoch`.
4. `encoded_win_prob` MUST be at least the minimum winning probability. A relay SHOULD use at least the winning probability of the ticket it received.
5. `channel_epoch` MUST be the channel's `channel_epoch`.
6. `challenge` MUST be `challenge_j`: from `ProofOfRelayValues` for `S`, from `ProofOfRelayString_{j-1}` for a relay.

#### Zero-value ticket: for `j` = `n`

The ticket for the final hop is a zero-value ticket. A channel from the creator to `N_n`, if it exists, MUST be ignored.

1. The creator MUST attach a well-formed, signed zero-value ticket.
2. `counterparty` MUST be the address of `N_n`.
3. `amount`, `index`, `channel_epoch` and `encoded_win_prob` MUST be 0.
4. `challenge` is `challenge_n` and MAY be random.

### 5.4. Ticket processing at a node

- The final hop (`N_n`) MUST NOT require its ticket to verify and MAY ignore it.
- A relay MUST pre-verify the ticket (Section 5.4.1), then validate it and create the ticket for the next hop (Section 5.4.2).
- Section 5.5.1 lists which failures are acknowledged.

#### 5.4.1. Ticket pre-verification

On any failure, relay `N_i` MUST discard the packet and MUST NOT acknowledge it.

1. The ticket MUST parse (Section 5.1).
2. Derive `own_i` from `SharedSecret_i` (Section 5.2.1).
3. Take `hint_{i+1}` from `ProofOfRelayString_i` in the packet header.
4. The `ECPoint` encoding of `ADD(MUL(own_i, G), hint_{i+1})` MUST equal the ticket's `challenge`.

#### 5.4.2. Ticket validation and replacement

On any failure, relay `N_i` MUST discard the packet and send a random acknowledgement (Section 5.5.1).

Let `P` be the address of the previous hop (resolved from its packet key, Section 4), `corr_channel` the channel `P` -> `N_i`, and `p = n - i` the
path position of `N_i` (from the packet header, see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).

1. `corr_channel` MUST exist and MUST NOT be `CLOSED`.
2. The signature MUST recover `P` from `H_ticket` computed with `channel_id = H(P || counterparty)`.
3. `counterparty` MUST be the address of `N_i`.
4. `amount` MUST be at least `floor(ticket_price / win_prob) * p`, with the ticket's `win_prob` as in Section 5.3, rule 2; a ticket with `m = 0` fails
   this check unless `ticket_price` is 0. A relay MAY require a higher local minimum.
5. `encoded_win_prob` MUST be at least the minimum winning probability.
6. `channel_epoch` MUST equal the `channel_epoch` of `corr_channel`.
7. `index` MUST be at least the `ticket_index` of `corr_channel`.
8. `amount` MUST NOT exceed the `balance` of `corr_channel`, minus the total `amount` of the relay's unredeemed winning tickets in `corr_channel`,
   minus the total expected value (`amount * win_prob`) of the tickets of `corr_channel` the relay holds unacknowledged (Section 5.5.2).
9. The relay SHOULD reject, without a time limit, a ticket whose (issuer, `channel_epoch`, `index`) passed checks 1–8 before. It MAY reject an `index`
   more than 4096 below the highest such `index` of the issuer and `channel_epoch`, and MUST NOT otherwise require indices to increase (mixing
   reorders packets). It MAY forget the recorded indices on restart.
10. If `corr_channel` is `PENDING_TO_CLOSE`, the relay SHOULD reject the ticket when `closure_time` has passed or is too close to redeem the ticket in
    time.
11. If the relay already holds an unacknowledged ticket for `N_{i+1}` with the same `hint_{i+1}`, it MUST reject the ticket and keep the stored one.

Then the relay:

- stores the ticket as _unacknowledged_, together with `own_i`, `N_{i+1}` and `hint_{i+1}`
- creates the ticket for `N_{i+1}` (Section 5.3): a multi-hop ticket if `p > 1`, otherwise a zero-value ticket. For `p > 1`, the channel `N_i` ->
  `N_{i+1}` MUST exist, MUST be `OPEN` and MUST cover the new ticket's `amount`.

### 5.5. Ticket acknowledgement

#### 5.5.1. Sending acknowledgement

```
Acknowledgement {             // 96 bytes
	half_key: ECScalar,       // 32 bytes, big-endian
	signature: Ed25519Signature   // 64 bytes
}
```

- `signature` MUST be an Ed25519 [03] signature over the 32 `half_key` bytes, made with the acknowledging node's packet key.
- Acknowledgements travel in acknowledgement packets, defined in [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md).
- A random acknowledgement has a uniformly random non-zero scalar of `E` as `half_key` and is signed as above.

`N_i` MUST acknowledge a packet to the node it received the packet from as follows; "none" means it MUST NOT acknowledge it:

| Outcome at `N_i`                                                                         | Acknowledgement                                 |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Packet forwarded                                                                         | `half_key = ack_i`, once handed to the next hop |
| Final packet with `NoAckFlag = 0`                                                        | `half_key = ack_i`                              |
| Final packet with `NoAckFlag = 1` (acknowledgement packet)                               | none                                            |
| Sphinx/MAC decoding, ticket parsing or PoR pre-verification failed                       | none                                            |
| Replayed packet                                                                          | none                                            |
| Header authenticated, ticket validation or processing failed (Section 5.4.2, duplicates) | random                                          |

A node SHOULD send each acknowledgement within 200 ms of the outcome (RECOMMENDED value). It MAY batch acknowledgements for the same peer into one
acknowledgement packet.

#### 5.5.2. Receiving an acknowledgement

1. The node MUST verify `signature` with the packet key of the peer the acknowledgement packet came from. An invalid acknowledgement MUST be
   discarded.
2. Compute `hint = MUL(half_key, G)`.
3. Find the unacknowledged ticket stored for that peer with this `hint`. If there is none, the acknowledgement SHOULD be discarded.
4. Compute `response = own_i + half_key` (modulo the group order of `E`).
5. The response MUST solve the challenge: the `ECPoint` encoding of `MUL(response, G)` MUST equal the ticket's `challenge`. Otherwise the ticket MUST
   be discarded.
6. The ticket is now _acknowledged_; `response` is a field element of `E`.

A relay SHOULD keep unacknowledged tickets for at least 30 s (RECOMMENDED value) and MAY discard them afterwards.

#### 5.5.3. Sender check

- `S` MAY verify the acknowledgement of `N_1`: `MUL(half_key, G)` MUST equal `hint_1` from `ProofOfRelayValues`. `S` MAY use a match as a delivery
  signal for the first hop.
- [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) relies on this check for PIX.

#### 5.5.4. Derivation of VRF parameters for an Acknowledged ticket

The ticket recipient derives VRF values for each acknowledged ticket. Let:

- `a` be the recipient's chain private key, `A = MUL(a, G)` and `addr` its address
- `H_ticket` be the ticket hash (Section 5.1) and `dst` the domain separator (Appendix 3)
- `HC` and `HS_V` be the functions of Appendix 1
- points enter hash inputs as 64 bytes `X || Y` (big-endian coordinates)

```
B = HC(addr || H_ticket, dst)
V = MUL(a, B)
R_G = MUL(r, G)
R_B = MUL(r, B)
h = HS_V(addr || A || V || R_G || R_B || H_ticket, dst)
s = r + h * a   (modulo the group order of E)
```

- `r` MUST be secret and unpredictable.
- `vrf_V` is `V` encoded as `X || Y` (64 bytes).

## 6. Ticket and Channel interactions

### 6.1. Discovering acknowledged winning tickets

An acknowledged ticket is _winning_ iff `luck <= encoded_win_prob`, where `luck` is the first 7 bytes, as a big-endian `u56`, of:

`H(H_ticket || vrf_V || response || signature)`

- `response`: 32-byte big-endian scalar (`ECScalar`).
- `signature`: the ticket's 64-byte signature.
- `encoded_win_prob` `w > 0` encodes the probability `(w + 1) / 2^56`, so `w = 2^56 - 1` encodes 1. Nodes treat `w = 0` as 0.
- Only a winning ticket's `amount` is claimable.

### 6.2. Claiming a winning ticket

The channel ledger redeems winning tickets. Let `addr` be the redeemer's address.

- Only the channel destination can redeem a ticket: the VRF and the channel ID bind it to the destination's address.
- The issuer MUST NOT redeem its own ticket.
- Recipients SHOULD redeem the winning tickets of a channel in ascending `index` order (a redemption invalidates all lower indices).

The redeemer submits:

| Value       | Content                                                              |
| ----------- | -------------------------------------------------------------------- |
| Ticket data | `channel_id`, `amount`, `index`, `channel_epoch`, `encoded_win_prob` |
| Signature   | the ticket's `signature` (`r`, `s` with the recovery bit)            |
| Response    | `response` (32 bytes)                                                |
| VRF         | `V`, `s`, `h`, `A`                                                   |
| Witnesses   | `MUL(s, B)`, `MUL(h, V)`, `MUL(s, G)`, `MUL(h, A)`                   |

The ledger MUST reject the redemption unless all of the following hold:

1. `amount` is at least `MIN_USED_BALANCE` and at most `MAX_USED_BALANCE`; `response` is less than the group order of `E`.
2. The channel `channel_id` is `OPEN` or `PENDING_TO_CLOSE`.
3. `channel_epoch` equals the channel's `channel_epoch`.
4. `index` is at least the channel's `ticket_index`.
5. The channel's `balance` is at least `amount`.
6. The ticket is winning (Section 6.1).
7. The VRF verifies: each witness equals the product it names; `h` and `s` are less than the group order; `V` and `A` are on `E`; the address of `A`
   is `addr`; and with `B = HC(addr || H_ticket, dst)`, `R_B = MUL(s, B) - MUL(h, V)` and `R_G = MUL(s, G) - MUL(h, A)`, `h` equals
   `HS_V(addr || A || V || R_G || R_B || H_ticket, dst)`.
8. With `H_ticket` computed using the `ECPoint` encoding of `MUL(response, G)` as `challenge`, the signer `Q` recovered from `signature` satisfies
   `H(Q || addr) = channel_id`.

On success the ledger:

1. sets the channel's `ticket_index` to `index + 1`
2. decreases the channel's `balance` by `amount`
3. adds `amount` to the balance of the channel redeemer -> issuer if that channel is not `CLOSED`, and otherwise transfers `amount` to the caller

## 7. Appendix 1

The current implementation of the Proof of Relay protocol (which is in correspondence with the HOPR Packet protocol from
[RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)):

- Hash function `H` is Keccak-256.
- Elliptic curve `E` is secp256k1, with generator `G`.
- `HS` (PoR) is `hash_to_field` [02] producing one scalar of `E` with `L = 48`, using `expand_message_xmd` with SHA3-256 and the DST
  `"secp256k1_XMD:SHA3-256_SSWU_RO_" || tag`.
- `HS_V` (VRF) is `hash_to_field` [02] producing one scalar of `E` with `L = 48`, using `expand_message_xmd` with Keccak-256 and the DST `dst` (32
  bytes).
- `HC` (VRF) is `hash_to_curve` [02] for secp256k1 (random-oracle variant, simplified SWU map), using `expand_message_xmd` with Keccak-256 and the DST
  `dst`.
- `ECPoint` is the last 20 bytes of `Keccak256(X || Y)`, where `X || Y` is the point in uncompressed form without the prefix byte (the point's
  address).
- `RawECPoint` is the 33-byte compressed SEC1 encoding of a point.
- `ECScalar` is a 32-byte big-endian scalar.
- Acknowledgement signatures are Ed25519 [03] signatures with the packet key.
- **MIN_USED_BALANCE** = 1 wei (`1e-18` HOPR).
- **MAX_USED_BALANCE** = 10^25 wei (`1e7` HOPR).

## 8. Appendix 2 (informative)

Ticket states and transitions of the current implementation. They are not part of the protocol.

- **Ticket**: all ticket fields, signature not yet verified. An unsigned ticket is never transmitted.
- **VerifiedTicket**: signature verified against `H_ticket` (`get_hash(domainSeparator)`); holds the hash and the recovered issuer.
- **UnacknowledgedTicket**: VerifiedTicket plus the recipient's own half-key (`own_i`), waiting for the acknowledgement.
- **AcknowledgedTicket**: VerifiedTicket plus `response`.
- **RedeemableTicket**: winning AcknowledgedTicket plus VRF parameters, ready for on-chain redemption.

```mermaid
flowchart TB
  A[Ticket] -->|verify| B(VerifiedTicket)
  B --> |leak| A
  A --> |sign| B
  B --> |into_unacknowledged| C(UnacknowledgedTicket)
  B --> |into_acknowledged| D(AcknowledgedTicket)
  C --> |acknowledge| D
  D --> |into_redeemable| E(RedeemableTicket)
```

- `sign`: requires all fields within bounds (`amount` < 10^25, `index` < 2^48, `channel_epoch` < 2^24); attaches the signature.
- `verify(issuer, domainSeparator)`: recovers the signer; fails unless it is `issuer`.
- `into_unacknowledged(own_key)`: binds `own_i`.
- `acknowledge(ack_key)`: computes `response`; fails with `InvalidChallenge` if it does not solve the challenge (Section 5.5.2).
- `into_redeemable(chain_keypair, domainSeparator)`: fails for the ticket's issuer (Section 6.2); derives the VRF parameters (Section 5.5.4).
- `leak`: drops the verified state; for debugging only.
- Unacknowledged tickets are typically indexed by (next hop, `hint`).

## 9. Appendix 3

Domain separator (`dst`) for the current implementation (in Solidity) is derived as:

```
domainSeparator = keccak256(
  abi.encode(
    keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
    keccak256(bytes("HoprChannels")),
    keccak256(bytes(VERSION)),
    chainId,
    address(this)
  )
)
```

## 10. Update Log

- v2.0.0 (2026-12-27): The document now follows hoprnet master ef812ec919. Ticket wire format without channel ID and index offset; ticket hash, luck
  (`<=`, with the signature) and VRF (bases `B` and `G`); chain keys and addresses; 96-byte Ed25519 acknowledgement and which failures are
  acknowledged; ticket index, value and validation rules; PoR byte layouts; channel life-cycle and redemption checks per the channel ledger; timers as
  recommendations. Ticket aggregation removed; implementation ticket states moved to an informative appendix.

## 11. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Faz-Hernandez, A., et al. (2023). [Hashing to Elliptic Curves](https://www.rfc-editor.org/rfc/rfc9380.html). _IETF RFC 9380_.

[03] Josefsson, S., & Liusvaara, I. (2017). [Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032.html). _IETF
RFC 8032_.

[04] Bloemen, R., Logvinov, L., & Evans, J. (2017). [EIP-712: Typed structured data hashing and signing](https://eips.ethereum.org/EIPS/eip-712).
_Ethereum Improvement Proposals_.

[05] Moore, R., & Johnson, N. (2019). [ERC-2098: Compact Signature Representation](https://eips.ethereum.org/EIPS/eip-2098). _Ethereum Improvement
Proposals_.
