# RFC-0011: Application Layer protocol

- **RFC Number:** 0011
- **Title:** Application Layer protocol
- **Status:** Finalised
- **Author(s):** Lukas Pohanka (@NumberFour8)
- **Created:** 2025-08-22
- **Updated:** 2026-12-15
- **Version:** v2.0.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md), [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md),
  [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md)

## 1. Abstract

This RFC describes the HOPR application layer protocol, a thin multiplexing layer that sits between the HOPR packet protocol
[RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md) and higher-level protocols such as the session protocol
[RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md) or session start protocol
[RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md). The application protocol enables HOPR nodes to distinguish between
different upper-layer protocols running over the same packet transport, similar to how TCP and UDP use port numbers to multiplex multiple applications
over IP.

The protocol consists of a simple tagging mechanism using 64-bit identifiers, allowing up to 2^61 distinct protocol types whilst reserving space for
future extensions.

## 2. Motivation

The HOPR network supports multiple upper-layer protocols that serve different purposes, including session management, path discovery, and application
data transport. Without a standardised method to distinguish between these protocols, nodes would be unable to properly route and handle packets
intended for specific purposes. The application layer protocol solves this by providing a lightweight tagging mechanism similar to port numbers in
TCP/UDP, enabling protocol multiplexing over the fixed-size HOPR packet format.

The protocol also defines the SURB signals that a node replying over SURBs sends in the `signals` field of the HOPR packet
([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series.

## 4. Introduction

The HOPR network can host multiple upper-layer protocols that serve different purposes. Examples include session management
([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)), session establishment
([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)), and path discovery
([RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md)). The application layer protocol described in this RFC creates a
thin multiplexing layer between the HOPR packet protocol ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)) and these
upper-layer protocols.

The application layer protocol serves two primary purposes:

1. **Protocol multiplexing**: enabling a node to distinguish between different upper-layer protocols and dispatch packets to the appropriate protocol
   handlers based on protocol tags
2. **SURB signals**: defining the `signals` values of the HOPR packet protocol that report the SURB stock of a node replying over SURBs (Appendix 1)

## 5. Specification

The application layer protocol wraps upper-layer `data` with a `Tag` that identifies the upper-layer protocol:

```
ApplicationData {
	tag: Tag,             // 64-bit protocol identifier
	data: [u8; <length>]  // Variable-length protocol data
}
```

**Tag structure:**

The `Tag` MUST be represented by 64 bits:

- The 3 most significant bits are reserved for future use. Senders MUST set them to 0, and receivers MUST ignore them.
- The remaining 61 bits identify the upper-layer protocol, giving 2^61 (approximately 2.3 × 10^18) tags.

**Protocol tag allocation:**

The `Tag` space is divided into ranges, so that core HOPR protocols have well-known tags:

| Tag                                         | Use                                                                                                                    |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `0x0000000000000000`                        | immediate-neighbour ping/pong only ([RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md)) |
| `0x0000000000000001`                        | Session Start protocol ([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md))                 |
| `0x0000000000000002`                        | Session data protocol ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)), all Sessions                |
| `0x0000000000000003` – `0x000000000000000e` | reserved, unassigned                                                                                                   |
| `0x000000000000000f`                        | catch-all for unknown or experimental protocols                                                                        |
| `0x0000000000000010` – `0x000000000000ffff` | node-internal                                                                                                          |
| `0x0000000000010000` – `0x1fffffffffffffff` | user-defined                                                                                                           |

- Senders MUST NOT use the reserved tags `0x03`–`0x0e`. Receivers MUST treat a received tag in this range as `0x0f`.
- All Sessions use tag `0x02`. Receivers MUST assign Session data to a Session by the pseudonym of the packet that carries it
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)), which is the Session ID
  ([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)), not by tag.
- Node-internal tags carry traffic that a node sends to itself, such as its loopback path probes and cover traffic:
  - Each node assigns its node-internal tags locally.
  - Applications MUST NOT use node-internal tags.
  - A receiver MAY drop a packet that carries a node-internal tag it does not expect.

### 5.1 Wire format encoding

The individual fields of `ApplicationData` MUST be encoded in the following order:

1. `tag`: unsigned 8 bytes, big-endian order, the 3 most significant bits MUST be cleared
2. `data`: opaque bytes, the upper layer protocol SHALL be responsible for the framing

Length rules:

- The encoded `ApplicationData` is the whole User payload of one HOPR packet
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)), which follows the SURBs in the unpadded packet payload; it carries no
  length field.
- The encoded `tag` plus `data` MUST be 8 to 3246 bytes (RFC-0004 message size without SURBs); receivers MUST drop it otherwise.
- `data` MAY be empty and MUST NOT exceed 3238 bytes.
- A packet that carries `k` SURBs leaves at most `3246 - 402·k` bytes for `tag` plus `data` (402 bytes per SURB, RFC-0004).

There is no flags field on the wire. SURB signals travel in the `signals` field of the HOPR packet; Appendix 1 lists their values.

## 6. Appendix 1

### SURB signals

The 4-bit `signals` field of the HOPR packet ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)) takes these values:

| Value | Name          | Meaning                                                                    |
| ----- | ------------- | -------------------------------------------------------------------------- |
| `0x0` | none          | no signal                                                                  |
| `0x1` | SURB distress | the sender's SURB stock for this pseudonym is below its distress threshold |
| `0x3` | Out of SURBs  | the packet used the sender's last SURB for this pseudonym; implies `0x1`   |

- Any other value makes the packet invalid, and the receiver rejects it as RFC-0004 requires.
- Senders MUST set `signals` to `0x0` on packets that are not sent over a SURB.
- A node sending a packet over a SURB SHOULD set `signals` from the number `n` of SURBs it still holds for that pseudonym after taking this one: `0x3`
  if `n = 0`, `0x1` if `1 ≤ n < threshold`, `0x0` otherwise.
- The distress threshold is local (RECOMMENDED value 500 SURBs).
- A receiver that tests for distress MUST also treat `0x3` as distress.
- It is OPTIONAL for any upper-layer protocol to react to these signals.

## 7. Update Log

- v2.0.0 (2026-12-15): The document now follows hoprnet master 85566e47e2.
  - Tags: `0x00` covers immediate-neighbour ping/pong only; `0x02` carries all Sessions, told apart by the packet pseudonym; `0x03`–`0x0e` reserved;
    `0x0f` catch-all; `0x10`–`0xffff` node-internal; user-defined tags start at `0x10000`.
  - Receivers ignore the 3 most significant tag bits and read `0x03`–`0x0e` as `0x0f`.
  - Removed the local `flags` field; signals are the RFC-0004 `signals` values, set only on packets sent over SURBs.
  - Added length bounds: 8 to 3246 bytes, `data` at most 3238 bytes.
  - The byte layout is unchanged; the protocol has no wire version field.

## 8. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.
