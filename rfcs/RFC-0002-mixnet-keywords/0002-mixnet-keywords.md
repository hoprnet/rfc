# RFC-0002: Common mixnet terms and keywords

- **RFC Number:** 0002
- **Title:** Common mixnet terms and keywords
- **Status:** Finalised
- **Author(s):** Tino Breddin (@tolbrino)
- **Created:** 2025-08-01
- **Updated:** 2026-12-27
- **Version:** v1.1.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md),
  [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md), [RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md),
  [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md), [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)

## 1. Abstract

This RFC provides a glossary of common terms and keywords related to mixnets and the HOPR protocol specifically. It aims to establish a shared
vocabulary for developers, researchers, and users involved in the HOPR project.

## 2. Motivation

The HOPR project involves a diverse community of people with different backgrounds and levels of technical expertise. A shared vocabulary is essential
for clear communication and a common understanding of the concepts and technologies used in the project. This RFC aims to provide a single source of
truth for the terminology used in the HOPR ecosystem.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01].

The terminology defined in this document serves as the authoritative reference for the terminology and conventions adopted across the HOPR RFC series.

- **Mixnet** (also known as a **Mix network**): a routing protocol that creates hard-to-trace communications by using a chain of proxy servers known
  as mixes, which take in messages from multiple senders, shuffle them, and send them back out in random order to the next destination.

- **Node**: a process that implements the HOPR protocol and participates in the mixnet. Nodes can be run by anyone. A node can be a sender,
  destination, or a relay node that helps to relay messages through the network. Also referred to as "peer" [02, 03].

- **Sender**: the node that initiates communication by sending out a packet through the mixnet. This is typically an application that wants to send a
  message anonymously [02, 03].

- **Destination**: the node that receives a message sent through the mixnet. Also referred to as "receiver" in some contexts [02, 03].

- **Entry node**: the node that requests a Session ([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)) and, once it is
  established, sends its forward packets.

- **Exit node**: the node that receives an Entry node's Session request and accepts or refuses it. Once it accepts, it is the destination of the
  Session's forward packets; it acts on the Entry's behalf and sends replies over the Entry's SURBs.

- **Peer**: a node that is connected to another node in the p2p network. Each peer has a unique identifier and can communicate with other peers. The
  terms "peer" and "node" are often used interchangeably.

- **Cover traffic**: artificial data packets introduced into the network to obscure traffic patterns with adaptive noise. These data packets can be
  generated on any node and are used to make it harder to distinguish between real user traffic and dummy traffic [02, 04].

- **Path**: the route a message takes through the mixnet, defined as a sequence of hops between sender and destination. A path can be direct from
  sender to destination, or it can go through multiple relay nodes before reaching the destination. Also referred to as "message path" [02, 03].

- **Forward path**: a path that is used to deliver a packet only in the direction from the sender to the destination.

- **Return path**: a path that is used to deliver a packet in the opposite direction to the forward path. The return path MAY be disjoint from the
  forward path.

- **Relay node**: a node that forwards messages from one node to another in the mixnet. Relay nodes help to obscure the sender's identity by routing
  messages through multiple nodes [02, 03].

- **Hop**: a relay node in the message path that is neither the sender nor the destination. For example, a 0-hop message is sent directly from the
  sender to the destination, while a 1-hop message goes through one relay node before reaching the destination. The terms "hop" and "relay" are often
  used interchangeably [02, 03]. More hops in the path generally increase the anonymity of the message, but also increase latency and cost. The
  destination of a packet is also called its final hop.

- **Mix nodes**: the proxy servers that make up the mixnet. They receive messages from multiple senders, shuffle them, and then send them back out in
  random order [02].

- **Layered encryption**: a technique where a message is wrapped in successive layers of encryption. Each intermediary node (or hop) can only decrypt
  its corresponding layer, revealing the next destination in the path [02, 05].

- **Metadata**: data that provides information about other data. In the context of mixnets, this includes things such as the sender's and
  destination's IP addresses, the size of the message, and the time it was sent or received. Mixnets work to shuffle this metadata to protect user
  privacy [02, 07].

- **Onion routing**: a technique for anonymous communication over a network. It involves encrypting messages in layers, analogous to the layers of an
  onion, which are then routed through a series of network nodes [05].

- **Public key cryptography**: a cryptographic system that uses pairs of keys: public keys, which may be disseminated widely, and private keys, which
  are known only to the owner. This is used to encrypt messages sent through the mixnet [02].

- **Sphinx**: a packet format that ensures unlinkability and layered encryption. It uses a fixed-size packet structure to resist traffic analysis
  [03].

- **Symmetric encryption**: a type of encryption where the same key is used to both encrypt and decrypt data [06].

- **Traffic analysis**: the process of intercepting and examining messages in order to deduce information from patterns in communication. Mixnets are
  designed to make traffic analysis very difficult [02].

- **Forward message**: a packet that is sent along the forward path. Also referred to as "forward packet".

- **Reply message**: a packet that is sent along the return path. Also referred to as "reply packet".

- **Pseudonym**: a random identifier that stands in for the sender's identity; the packet header carries it to the destination, and replies over the
  sender's SURBs carry the same pseudonym ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)). An Entry node keeps one
  pseudonym for the whole life of a Session ([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)).

- **SURB** (**single-use reply block**): a return-path header that the sender builds for its pseudonym and sends inside a forward packet, letting the
  destination send exactly one reply packet [03]. A HOPR SURB reveals the first hop and the length of the return path
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)); with at least one relay, the destination learns neither the sender's
  identity nor the other relays.

- **HOPR network**: the decentralised network of HOPR nodes that relay messages to provide privacy-preserving communications with economic incentives.

- **HOPR node**: a participant in the HOPR network that implements the full HOPR protocol stack and can send, receive, and relay messages while
  participating in the payment system.

- **Session**: an established communication channel between two HOPR nodes for exchanging multiple messages with state management and reliability
  features.

- **Proof of relay**: a cryptographic proof that demonstrates a HOPR node has correctly relayed a message and is eligible to receive payment for the
  relay service.

- **Channel**: a payment channel between two HOPR nodes that enables efficient micropayments for relay services without requiring blockchain
  transactions for each payment.

- **Ticket**: a signed probabilistic payment that a node attaches to each packet for the next hop, drawn on its channel to that hop and bound to the
  packet by a proof-of-relay challenge; the next hop can redeem it only if it wins and its challenge is solved. The ticket to the final hop has zero
  value and uses no channel ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)).

- **Acknowledgement** (**packet acknowledgement**): a signed message that a node returns to the previous hop for a received packet; it carries the
  half-key the previous hop needs to solve its ticket's challenge ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)). Session frame
  acknowledgements ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)) are a different message.

- **Mixer**: a HOPR protocol component that introduces independent random per-packet delays to break timing correlation attacks and enhance traffic
  analysis resistance ([RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md)).

- **PIX** (**Protocol for Incentivization of eXits**): the protocol by which an Entry node pays an Exit node for the return traffic the Exit sends
  back to it ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md), Draft); the Session Start
  protocol carries its negotiation and commitment messages.

## 4. Update Log

- v1.1.0 (2026-12-27): Added Entry node, Exit node, pseudonym, SURB, ticket, acknowledgement and PIX. Hop: the destination is also called the final
  hop. Mixer now says independent random per-packet delays instead of batching. Follows hoprnet master 85566e47e2.

## 5. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Chaum, D. (1981). [Untraceable Electronic Mail, Return Addresses, and Digital Pseudonyms](https://www.freehaven.net/anonbib/cache/chaum-mix.pdf).
_Communications of the ACM, 24_(2), 84-90.

[03] Danezis, G., & Goldberg, I. (2009). [Sphinx: A Compact and Provably Secure Mix Format](https://cypherpunks.ca/~iang/pubs/Sphinx_Oakland09.pdf).
_2009 30th IEEE Symposium on Security and Privacy_, 262-277.

[04] K. Sampigethaya and R. Poovendran, A Survey on Mix Networks and Their Secure Applications. Proceedings of the IEEE, vol. 94, no. 12, pp.
2142-2181, Dec. 2006.

[05] Reed, M. G., Syverson, P. F., & Goldschlag, D. M. (1998).
[Anonymous Connections and Onion Routing](https://www.onion-router.net/Publications/JSAC-1998.pdf). _IEEE Journal on Selected Areas in Communications,
16_(4), 482-494.

[06] Shannon, C. E. (1949). Communication Theory of Secrecy Systems. _Bell System Technical Journal, 28_(4), 656-715. DOI:
10.1002/j.1538-7305.1949.tb00928.x

[07] Cheu, A., Smith, A., Ullman, J., Zeber, D., & Zhilyaev, M. (2019, April). Distributed differential privacy via shuffling. In Annual international
conference on the theory and applications of cryptographic techniques (pp. 375-403). Cham: Springer International Publishing.
