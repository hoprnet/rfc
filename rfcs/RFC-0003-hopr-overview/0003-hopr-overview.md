# RFC-0003: HOPR Overview

- **RFC Number:** 0003
- **Title:** HOPR Overview
- **Status:** Finalised
- **Author(s):** Tino Breddin (@tolbrino)
- **Created:** 2025-09-11
- **Updated:** 2026-12-27
- **Version:** v1.1.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md), [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md),
  [RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md), [RFC-0007](../RFC-0007-economic-reward-system/0007-economic-reward-system.md),
  [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md), [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md),
  [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md),
  [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md),
  [RFC-0014](../RFC-0014-path-finding/0014-path-finding.md)

## 1. Abstract

This RFC provides an introductory overview of the HOPR network (also referred to as HOPRnet) and its associated protocol stack. HOPR is a
decentralised and incentivised mix network that enables privacy-preserving communication by routing messages through multiple relay nodes using onion
routing.

HOPR's key innovation is the proof-of-relay mechanism, which addresses the challenge of establishing economically sustainable anonymous communication
networks. By combining cryptographic proofs with economic incentives, HOPR enables scalable privacy infrastructure that becomes stronger with
increased adoption, in contrast to volunteer-based networks that struggle with sustainability and performance issues.

This document serves as the primary entry point for understanding the HOPR network as outlined in these RFCs. It introduces the network architecture
and protocol stack at a conceptual level and provides references to additional RFCs that define specific implementation details. The intended audience
includes researchers, developers, and infrastructure operators seeking to understand or implement privacy-preserving communication systems based on
the HOPR protocol.

## 2. Motivation

In the contemporary digital environment, privacy-preserving communication has become essential for safeguarding user data, supporting freedom of
expression, and maintaining confidentiality in both personal and professional contexts. Conventional internet protocols provide inadequate protection
for privacy, as metadata and traffic patterns can be analysed to infer sensitive information about users and their communications.

The HOPR protocol addresses these privacy challenges by implementing a decentralised mix network that:

- **Provides metadata privacy**: Unlike traditional communication networks that expose communication patterns, HOPR obscures sender-receiver
  relationships through traffic mixing and onion routing [01, 02]
- **Offers economic incentives**: Node operators are compensated for relaying traffic, thereby creating an economically sustainable privacy
  infrastructure
- **Ensures decentralisation**: No single entity controls the network, mitigating the risks of censorship and eliminating single points of failure
- **Maintains accessibility**: Applications can integrate HOPR's privacy capabilities without requiring users to understand complex cryptographic
  concepts

The HOPR protocol is designed to be transport-agnostic, enabling operation over standard internet infrastructures while preserving robust privacy
guarantees. By combining established cryptographic primitives with novel incentive mechanisms, HOPR offers a practical and scalable solution for
privacy-preserving communication.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [03].

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series.

## 4. Network Overview

The HOPR network is a decentralised, peer-to-peer mix network that provides privacy-preserving communication through multi-hop routing. The network
architecture consists of several key components that work together to ensure metadata privacy whilst incentivising participation through economic
rewards.

### 4.1 Network Architecture

The HOPR network comprises different node roles based on their function in message routing:

- **Entry nodes**: nodes that initiate communication sessions and inject messages into the network
- **Relay nodes**: intermediate nodes that forward messages along routing paths and receive payment for their relay services
- **Exit nodes**: nodes that accept or refuse an Entry node's Session request; once they accept, they are the destination of its forward packets, act
  on the Entry's behalf and reply over its SURBs
- **Payment infrastructure**: on-chain payment channels that enable efficient microtransactions between nodes without requiring a blockchain
  transaction for each payment

Every HOPR node can simultaneously act as an Entry node, relay node, and Exit node depending on the context of different message flows. The
distinction between these roles is functional rather than structural: Entry and Exit are a node's roles in a Session
([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)), and relay is its role in a packet's path.

### 4.2 Path Construction

Messages in the HOPR network are routed through multi-hop paths to provide privacy protection. Path construction involves three phases:

1. **Path discovery**: nodes discover available relay nodes through automated probing mechanisms detailed in
   [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md). This process identifies which nodes are reachable, reliable, and
   have open payment channels.
2. **Path selection**: senders pick a path, for the hop count they request, by weighted random selection that favours reliable, low-latency,
   well-funded paths, as specified in [RFC-0014](../RFC-0014-path-finding/0014-path-finding.md).
3. **Onion routing**: messages are encrypted in multiple layers using the Sphinx packet format [02, 04], with each relay node able to decrypt only one
   layer to reveal the next hop whilst keeping the sender, final destination, and full path hidden.

### 4.3 Economic Incentives

The HOPR network employs economic incentives to ensure sustainable operation and encourage node participation:

- **Micropayments**: relay nodes receive small probabilistic payments for each message they forward. Payments are made through tickets that have a
  winning probability, enabling efficient micropayments without excessive on-chain transactions.
- **Proof of relay**: cryptographic proofs ensure that relay nodes actually forward messages before receiving payment. This mechanism is detailed in
  [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md) and prevents nodes from claiming payment without providing service.
- **Payment channels**: unidirectional payment channels between nodes enable efficient microtransactions without high blockchain fees [05]. Channels
  are established on-chain but allow many off-chain payments, settling only periodically or when channels close.
- **Staking rewards**: nodes that stake tokens and maintain open payment channels receive additional rewards as described in
  [RFC-0007](../RFC-0007-economic-reward-system/0007-economic-reward-system.md), creating incentives for network participation beyond per-message
  payments.
- **Exit incentives**: an Entry node pays the Exit node for the return traffic the Exit sends back to it, via PIX
  ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md), Draft), whose negotiation and
  commitment messages the Session Start protocol carries.

### 4.4 Privacy Properties

The network architecture provides several key privacy guarantees through its layered security approach:

- **Sender anonymity**: relay nodes cannot determine the original sender of a message due to onion routing. Each node only knows the immediate
  previous hop, not the ultimate source [06].
- **Receiver anonymity**: only the last relay sees the destination node; earlier relays learn their next hop but not the destination. In a Session
  with at least one relay on each path, the Exit sees the Session target but not the Entry's identity [06].
- **Unlinkability**: observers cannot link multiple messages from the same sender or to the same receiver [06]. Different messages may take different
  paths, and the encryption prevents correlation.
- **Traffic analysis resistance**: random delays introduced by the mixer component ([RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md)) and packet
  mixing prevent timing correlation attacks [07]. This ensures that an observer cannot correlate incoming and outgoing packets based on timing
  patterns.

These properties hold even against an adversary who controls a subset of the network nodes, as long as at least one honest node exists in each routing
path.

## 5. Protocol Overview

The HOPR protocol stack consists of multiple layers that work together to provide privacy-preserving communication with economic incentives. This
section provides a high-level overview of the protocol components and their interactions.

### 5.1 Protocol Architecture

The HOPR protocol is organised into five layers, arranged as follows:

```
┌─────────────────────────────────────┐
│        Application Layer            │
├─────────────────────────────────────┤
│      Session Management Layer       │
├─────────────────────────────────────┤
│       HOPR Application Protocol     │
├─────────────────────────────────────┤
│        HOPR Packet Protocol         │
├─────────────────────────────────────┤
│        Transport Layer              │
└─────────────────────────────────────┘
```

From top to bottom, these layers provide the following functionalities:

**Application layer**: Support for applications and services **Session management layer**: Session establishment and data transfer **HOPR application
protocol**: Message routing and protocol multiplexing **HOPR packet protocol**: Onion routing and encryption **Transport layer**: Network
communication

### 5.2 Core Protocol Components

#### 5.2.1 HOPR Packet Protocol

The HOPR packet protocol ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)) defines the fundamental packet format and
processing rules that enable onion routing:

- **Onion encryption**: multi-layer encryption ensures that each relay node can decrypt only one layer to reveal the next hop's address, maintaining
  sender and destination anonymity throughout the routing process.
- **Sphinx-based design**: based on the Sphinx packet format [04] with extensions for incentivisation. Sphinx provides compact headers and strong
  cryptographic guarantees about packet unlinkability.
- **Fixed packet size**: all packets have identical size (including header, payload, and proof-of-relay information) to prevent traffic analysis based
  on packet size [07]. To achieve this, variable-length messages are padded to the maximum size.
- **Single-use reply blocks (SURBs)**: SURBs enable recipients to send reply messages back to anonymous senders without knowing their identity,
  supporting bidirectional communication whilst preserving anonymity.

#### 5.2.2 Proof of Relay

The proof of relay mechanism ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)) ensures that relay nodes actually forward packets before
receiving payment:

- **Cryptographic proofs**: each packet contains cryptographic challenges that can only be solved by a node that successfully delivers a packet to the
  next hop. The solution serves as mathematical proof that the relay service was performed.
- **Payment integration**: proofs are cryptographically bound to payment tickets. Relay nodes can only claim payment by presenting valid proofs,
  ensuring that compensation is tied to actual work performed.
- **Fraud prevention**: a relay that does not deliver the packet cannot obtain the next hop's acknowledgement, so its ticket cannot be redeemed;
  tickets with invalid proofs are rejected on-chain.

#### 5.2.3 Traffic Mixing

The HOPR mixer ([RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md)) provides traffic analysis resistance through temporal mixing:

- **Per-packet delay**: each packet gets an independent random delay before sending, breaking timing correlations between incoming and outgoing
  packets [01, 06].
- **Local parameters**: each node chooses its delay parameters, trading privacy protection against latency.

#### 5.2.4 Session Management

Session protocols provide higher-level communication primitives on top of the basic packet transport:

- **Session establishment**: [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md) defines how nodes establish communication
  sessions with capability negotiation, session identifier exchange, and keep-alive mechanisms. When an Entry pays the Exit, the Start protocol also
  negotiates PIX ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md), Draft).
- **Data transfer**: [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md) provides both reliable and unreliable data transmission modes.
  Reliable mode includes frame acknowledgements, retransmissions, and in-order delivery, whilst unreliable mode offers lower latency for applications
  that can tolerate packet loss.
- **Message fragmentation**: sessions handle segmentation of large messages into multiple packets and reassembly at the destination, transparently
  managing the fixed packet size constraint.
- **Connection management**: session lifecycle management including error handling, timeout management, and graceful termination.

#### 5.2.5 Economic System

The economic reward system ([RFC-0007](../RFC-0007-economic-reward-system/0007-economic-reward-system.md)) incentivises network participation through
multiple mechanisms:

- **Staking rewards**: nodes that stake tokens receive rewards proportional to their stake, encouraging long-term network commitment and providing
  economic security.
- **Payment channels**: unidirectional payment channels enable efficient micropayments between nodes [05]. Channels are funded on-chain but support
  many off-chain transactions, minimising blockchain costs.
- **Fair distribution**: rewards are distributed equitably based on staked amounts and network participation, ensuring that nodes with open channels
  and good connectivity receive appropriate compensation.
- **Quality-of-service incentives**: the reward system considers node reliability and availability, incentivising operators to maintain high-quality
  service.

### 5.3 Protocol Flow

A typical message transmission through the HOPR network follows this flow:

1. **Path discovery**: the sender discovers available relay nodes through active probing and constructs a routing path based on network topology,
   channel availability, and performance metrics.
2. **Session establishment**: if reliable delivery or bidirectional communication is required, the sender establishes a session with the recipient
   using the session start protocol. For simple one-way messages, this step may be skipped.
3. **Packet construction**: the message (possibly fragmented into multiple packets) is encrypted in multiple layers using onion encryption. Each layer
   includes routing information for one hop and cryptographic challenges for proof of relay.
4. **Routing**: packets are forwarded through the selected path, with each relay node:
   - Removing one layer of encryption to reveal the next hop's address
   - Applying random delays through the mixer component
   - Solving cryptographic challenges to generate proofs of relay
   - Claiming payment tickets upon successful delivery to the next hop
5. **Delivery**: the destination (for a Session, the Exit node) decrypts the final layer.

### 5.4 Integration Points

The HOPR protocol provides multiple integration points to support various applications and use cases:

- **Application protocol**: [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md) defines a lightweight multiplexing layer that
  allows multiple higher-level protocols to coexist over the HOPR packet transport, similar to port numbers in TCP/UDP.
- **Transport independence**: the protocol can operate over different network transports (TCP, UDP, QUIC, etc.), making it deployable in various
  network environments without requiring specific infrastructure.
- **API compatibility**: through the session protocols, HOPR provides familiar networking APIs (stream-based and datagram-based) to ease application
  integration and lower the barrier to adoption.
- **Extensibility**: the modular design allows for protocol extensions and improvements without breaking existing implementations. New features can be
  negotiated during session establishment through capability flags.

## 6. Update Log

- v1.1.0 (2026-12-27): §4.1, §5.3: Entry and Exit are Session roles (RFC-0002), relay is a path role. Path selection now refers to RFC-0014. Added
  Exit incentives via PIX (RFC-0012) to §4.3 and §5.2.4. §4.4: only the last relay sees the destination; with relays on both paths, the Exit sees the
  Session target but not the Entry's identity. §5.2.4: Session acknowledgements are frame acknowledgements (RFC-0008). §5.2.2 no longer claims
  slashing; an undelivered packet's ticket cannot be redeemed. §5.2.3 is generic: independent random per-packet delays. Follows hoprnet master
  85566e47e2.

## 7. References

[01] Chaum, D. (1981). [Untraceable Electronic Mail, Return Addresses, and Digital Pseudonyms](https://www.freehaven.net/anonbib/cache/chaum-mix.pdf).
_Communications of the ACM, 24_(2), 84-90.

[02] Reed, M. G., Syverson, P. F., & Goldschlag, D. M. (1998).
[Anonymous Connections and Onion Routing](https://www.onion-router.net/Publications/JSAC-1998.pdf). _IEEE Journal on Selected Areas in Communications,
16_(4), 482-494.

[03] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[04] Danezis, G., & Goldberg, I. (2009). [Sphinx: A Compact and Provably Secure Mix Format](https://cypherpunks.ca/~iang/pubs/Sphinx_Oakland09.pdf).
_2009 30th IEEE Symposium on Security and Privacy_, 262-277.

[05] Poon, J., & Dryja, T. (2016).
[The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments](https://lightning.network/lightning-network-paper.pdf). Lightning Network
Whitepaper.

[06] Pfitzmann, A., & Köhntopp, M. (2001).
[Anonymity, Unobservability, and Pseudonymity—A Proposal for Terminology](https://www.freehaven.net/anonbib/cache/terminology.pdf). In _Designing
Privacy Enhancing Technologies_ (pp. 1-9). Springer.

[07] Raymond, J. F. (2001).
[Traffic Analysis: Protocols, Attacks, Design Issues, and Open Problems](https://www.freehaven.net/anonbib/cache/raymond-thesis.pdf). In _Designing
Privacy Enhancing Technologies_ (pp. 10-29). Springer.
