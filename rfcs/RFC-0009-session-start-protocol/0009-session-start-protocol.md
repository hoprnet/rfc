# RFC-0009: Session Start Protocol

- **RFC Number:** 0009
- **Title:** Session Start Protocol
- **Status:** Finalised
- **Author(s):** Tino Breddin (@tolbrino), Lukas Pohanka (@NumberFour8)
- **Created:** 2025-08-20
- **Updated:** 2026-12-17
- **Version:** v5.1.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md), [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md),
  [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md),
  [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)

## 1. Abstract

This RFC specifies the HOPR session start protocol, which provides a handshake mechanism for establishing communication sessions between peers in the
HOPR mixnet. The protocol manages session establishment, lifecycle management, and capability negotiation, using HOPR packets as the underlying
transport layer. It defines a standardised method for initiating sessions, exchanging session parameters (identifiers, targets, and capabilities), and
maintaining session state through periodic keep-alive messages.

Data transfer over an established session is specified separately, in [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md).

## 2. Motivation

A session needs a handshake before data flows over [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md). The session start protocol
provides:

1. **Session establishment**: a handshake with capability negotiation before data flows.
2. **Session identification**: a session ID and a target that both peers agree on.
3. **Lifecycle management**: timeouts, repeats and resumption.
4. **Error handling**: error codes that separate retryable from permanent failures.
5. **Liveness maintenance**: keep-alives for long-lived sessions.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series. Additionally, this document defines the following session start protocol-specific terms:

- **challenge**: A 64-bit unsigned integer, big-endian, that correlates a `StartSession` with its reply and identifies the session instance it opens.
  Section 4.11 states how it is chosen.

- **session target**: The destination or purpose of a session, such as an address or a service identifier, CBOR-encoded [02] (Section 4.3.2).

- **session capabilities**: A bitmap of session features negotiated at establishment (Section 4.3.1).

- **session ID**: The entry node's 10-byte packet pseudonym ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)), CBOR-encoded
  as a byte string. It identifies the session on both peers (see Appendix 1).

- **session instance**: One establishment of a session under a pseudonym, identified by the challenge of the `StartSession` that opened it. A
  resumption (Section 4.14) replaces the instance and keeps the session ID.

- **entry node**: The node that initiates a session establishment request. The entry node chooses the pseudonym and the challenge and specifies the
  desired session target and capabilities.

- **exit node**: The node that receives and responds to a session establishment request. The exit node validates the request and returns a
  `SessionEstablished`, `SessionResumed` or `SessionError` message.

## 4. Specification

### 4.1 Protocol Overview

Version 4 of the protocol defines eight message types:

1. **StartSession**: Initiates a new session, carrying the challenge, target endpoint, and capability flags.
2. **SessionEstablished**: Confirms a successful session establishment, returning the original challenge and the session ID.
3. **SsaCommit**: The entry node's commitments to a Session Stealth Address (SSA), for PIX.
4. **SsaRequest**: The exit node's request for new SSAs, or for missing `SsaCommit` parts, for PIX.
5. **SessionError**: Reports a failure with a specific error code, identified by a challenge or by the session ID.
6. **KeepAlive**: Keeps a session alive and carries SURB balancer data.
7. **ForwardReceipts**: Reports to the entry node which session packets reached the exit node (Section 4.13).
8. **SessionResumed**: Confirms that the exit node took over a session it held, in answer to a resume attempt (Section 4.14).

- Start messages are carried as application data with tag `0x01` ([RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)).
- The entry node MUST attach SURBs to every `StartSession`, since the exit node sends all its messages over SURBs
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).

### 4.2 Message Format

Every message starts with a common header:

```mermaid
packet
title "Common Message Format"
+8: "Version"
+8: "Type"
+16: "Length"
+32: "Payload (variable-length)"
+32: "..."
```

| Field       | Size     | Description               | Value                         |
| ----------- | -------- | ------------------------- | ----------------------------- |
| **Version** | 1 byte   | Protocol version          | MUST be `0x04` for version 4  |
| **Type**    | 1 byte   | Message type discriminant | See Message Types table below |
| **Length**  | 2 bytes  | Payload length in bytes   | 0-65535                       |
| **Payload** | Variable | Message-specific data     | CBOR-encoded where applicable |

#### 4.2.1 Message Types

| Type Code | Name               | Description                                            |
| --------- | ------------------ | ------------------------------------------------------ |
| `0x00`    | StartSession       | Initiates a new session                                |
| `0x01`    | SessionEstablished | Confirms session establishment                         |
| `0x02`    | SsaCommit          | Client's commitment to Session Stealth Addresses (SSA) |
| `0x03`    | SsaRequest         | Server's commitment to Session Stealth Addresses (SSA) |
| `0x04`    | SessionError       | Reports a refusal or closes a session                  |
| `0x05`    | KeepAlive          | Maintains session liveness                             |
| `0x06`    | ForwardReceipts    | Exit node's receipts of forward session packets        |
| `0x07`    | SessionResumed     | Confirms the takeover of a held session                |

A receiver MUST drop a message with an unknown type code.

#### 4.2.2 Byte Order

All multi-byte integers MUST be encoded and read in network byte order (big-endian), including:

- **Length** field (2 bytes) in the common message format
- **Challenge** field (8 bytes) in `StartSession`, `SessionEstablished`, `SessionResumed`, and `SessionError` messages
- **Additional Data** field (16 bytes) in `StartSession` messages
- **Additional Data** field (8 bytes) in `KeepAlive` messages
- **Stream Base** field (4 bytes) in `SessionResumed` messages
- **`Seq`**, **`FirstSeq`**, **Count** and **Tags** fields in `ForwardReceipts` messages
- All integer fields of `SsaCommit` and `SsaRequest` messages
- Any future numeric fields added to the protocol

### 4.3 StartSession Message

The entry node sends `StartSession` to open a session.

```mermaid
packet
title "StartSession Message"
+64: "Challenge"
+8: "Capabilities"
+128: "Additional Data"
+56: "Target (CBOR, variable-length)"
+32: "..."
```

| Field               | Size     | Description                         | Notes                                         |
| ------------------- | -------- | ----------------------------------- | --------------------------------------------- |
| **Challenge**       | 8 bytes  | Challenge for correlating responses | See Section 4.11                              |
| **Capabilities**    | 1 byte   | Session capabilities bitmap         | See Capability Flags table                    |
| **Additional Data** | 16 bytes | Capability-dependent options        | See Additional Data table; all zero if unused |
| **Target**          | Variable | CBOR-encoded session target         | See Section 4.3.2                             |

Additional Data layout (bit 127 is the most significant):

| Bits    | Content                                                                                        |
| ------- | ---------------------------------------------------------------------------------------------- |
| 127..96 | PIX parameters word (Section 4.8.1) if `UsePIX` is set, otherwise zero                         |
| 95..64  | Desired SURB buffer size if `NoRateControl` is unset, otherwise zero; zero means not announced |
| 63..42  | Reserved; MUST be zero, ignored by receivers                                                   |
| 41..34  | PIX deposit pool id (Section 4.3.3) if `UsePIX` is set, otherwise zero                         |
| 33      | Resume attempt (Section 4.14)                                                                  |
| 32      | Forward receipts requested (Section 4.13)                                                      |
| 31..0   | Entry node's session idle timeout in whole seconds; zero means not announced                   |

- Receivers MUST ignore Additional Data bits they do not know.
- If no SURB buffer size is announced, the exit node uses a local default.
- An exit node that sends periodic `BalancerState` keep-alives on an idle session SHOULD send one at least every quarter of the announced idle
  timeout, so that the entry node's session does not idle out.

#### 4.3.1 Capability Flags

Bits are numbered from the least significant bit of the capabilities byte.

| Bit | Flag Name          | Description                                                                                                                                                                                 |
| --- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | NoDelay            | Disable packet buffering; in unreliable mode, one application datagram per frame ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md) Section 4.6.1). Set together with bit 3 |
| 1   | RetransmissionNack | NACK-based frame retransmission. Set together with bit 3                                                                                                                                    |
| 2   | RetransmissionAck  | ACK-based frame retransmission. Set together with bit 3                                                                                                                                     |
| 3   | Segmentation       | Frame segmentation and reassembly                                                                                                                                                           |
| 4   | NoRateControl      | Disable SURB-based egress rate control; applies to the exit node only                                                                                                                       |
| 5   | UsePIX             | Use the PIX incentivization protocol for this session                                                                                                                                       |
| 6   | Resumable          | The entry node implements resumption (Section 4.14). Set only together with bit 5                                                                                                           |
| 7   | Reserved           | MUST be zero                                                                                                                                                                                |

- Bits 1 and 2 together select combined ACK- and NACK-based retransmission.
- A receiver MUST ignore unknown capability bits, and MUST drop a `StartSession` whose known bits form an invalid combination (bit 0, 1 or 2 without
  bit 3) as malformed.
- With bit 5, an exit node that does not accept the PIX parameters in Additional Data, or does not serve the offered deposit pool (Section 4.3.3),
  refuses with `UnacceptablePixParams` ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)
  Section 2.3.7).

#### 4.3.2 Session Target

In HOPR, the target is a CBOR [02] value of the form below. Each enumeration is a map with one entry whose key is the variant name as a text string.

```text
Target   = { "UdpStream": Host } / { "TcpStream": Host } / { "ExitNode": uint }  ; service ID, u32
Host     = { "Plain": IpOrHost } / { "Sealed": [* uint] }                        ; bytes as an array of u8
IpOrHost = { "Dns": [tstr, uint] } / { "Ip": SockAddr }                          ; DNS name and u16 port
SockAddr = { "V4": [[4*4 uint], uint] } / { "V6": [[16*16 uint], uint] }         ; address octets and u16 port
```

- `ExitNode` names a service local to the exit node; it cannot be sealed.
- `Sealed` is reserved for a host encrypted to the exit node; the encryption is unspecified, and entry nodes SHOULD NOT send it.

#### 4.3.3 PIX Deposit Pool

With `UsePIX`, Additional Data bits 41..34 carry the id of the deposit pool the entry node offers for the session's deposits. The ids are assigned by
the registry of [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Appendix 6; id `0` is the
network's original pool.

- The entry node chooses the pool. It MUST NOT offer an id the registry has not assigned.
- An exit node MUST refuse an offer of a pool it does not serve with `UnacceptablePixParams`. This applies to a resume attempt too, before the checks
  of Section 4.14.
- No message confirms the pool: a request for new SSAs (Section 4.8) is the exit node's agreement to the offered pool, and its deposit data is that
  pool's.
- The pool is fixed for the pseudonym: a resume attempt carries the pool id of the held session (Section 4.14), and an exit node that holds a PIX
  session under the pseudonym refuses a `StartSession` that offers another pool with `NotResumable` (Section 4.15).
- An entry node MUST NOT offer another pool under a pseudonym for which it still holds PIX state; it uses a fresh pseudonym. A request for new SSAs
  names its session by pseudonym only, so a late one from the earlier session could not be told from one of the new session.
- An exit node that predates these bits ignores them and serves pool `0`, which the entry node cannot detect; Section 6.1 gives the rule that covers
  this.

### 4.4 SessionEstablished Message

The exit node sends `SessionEstablished` to accept a `StartSession`.

```mermaid
packet
title "SessionEstablished Message"
+64: "Original Challenge"
+32: "Session ID (CBOR, variable-length)"
+32: "..."
```

| Field                  | Size     | Description                           | Notes                                                                       |
| ---------------------- | -------- | ------------------------------------- | --------------------------------------------------------------------------- |
| **Original Challenge** | 8 bytes  | Challenge from `StartSession` message | MUST exactly match the challenge from the initiating `StartSession` request |
| **Session ID**         | Variable | CBOR-encoded session identifier       | MUST equal the pseudonym the `StartSession` was sent under (Appendix 1)     |

The entry node MUST reject a `SessionEstablished` whose session ID differs from its pseudonym.

#### 4.4.1 SessionResumed Message

The exit node sends `SessionResumed` in place of `SessionEstablished`, and only in answer to a resume attempt it accepted (Section 4.14).

```mermaid
packet
title "SessionResumed Message"
+64: "Original Challenge"
+32: "Stream Base"
+32: "Session ID (CBOR, variable-length)"
+32: "..."
```

| Field                  | Size     | Description                                               | Notes                                               |
| ---------------------- | -------- | --------------------------------------------------------- | --------------------------------------------------- |
| **Original Challenge** | 8 bytes  | Challenge of the resume attempt                           | MUST exactly match the challenge of the attempt     |
| **Stream Base**        | 4 bytes  | First frame ID of the resumed session, in both directions | 1 to 2^31 inclusive                                 |
| **Session ID**         | Variable | CBOR-encoded session identifier                           | MUST equal the pseudonym the attempt was sent under |

- The exit node MUST choose a Stream Base above every frame ID the held session's stream has used in either direction.
- Both directions of the resumed session number their frames from the Stream Base ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)).
- The entry node MUST reject a `SessionResumed` if any of the following holds:
  - its session ID differs from the entry node's pseudonym;
  - the Stream Base is 0 or greater than 2^31;
  - the entry node made no resume attempt with this challenge;
  - the session's capabilities do not select unreliable mode (bit 3 set, bits 1 and 2 clear).

### 4.5 SessionError Message

`SessionError` reports a refusal or closes a session; the receiver fails the pending request or closes the session, and does not reply.

```mermaid
packet
title "SessionError Message"
+8: "Identifier Type"
+64: "Challenge or Session ID (CBOR, variable-length)"
+8: "Reason"
```

| Field               | Size                | Description                     | Notes                                                                       |
| ------------------- | ------------------- | ------------------------------- | --------------------------------------------------------------------------- |
| **Identifier Type** | 1 byte              | Kind of identifier that follows | `0x00` = challenge, `0x01` = session ID                                     |
| **Identifier**      | 8 bytes or variable | Challenge or session ID         | Challenge from `StartSession` (`0x00`), or CBOR-encoded session ID (`0x01`) |
| **Reason**          | 1 byte              | Error reason code               | See Error Codes table below; always the last byte of the message            |

Identifier rules:

- A refusal of a `StartSession` is identified by its challenge.
- After establishment, the exit node identifies the session by session ID. For a session whose entry node set `Resumable`, it MUST instead use the
  challenge that opened the instance it closes.
- The entry node always identifies an established session by session ID.
- A receiver of a challenge-identified error after establishment MUST close only the session instance that challenge opened.
- A receiver MUST drop an error that names neither a pending request nor a session instance it holds.

#### 4.5.1 Error Codes

| Code   | Name                    | Description                                                                                                                                                                                                                            | Recommended Action                                                                                              |
| ------ | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `0x00` | Unknown Error           | Unspecified error condition                                                                                                                                                                                                            | Retry with different parameters or select alternative exit node                                                 |
| `0x01` | No Slots Available      | Exit node has no available session slots                                                                                                                                                                                               | Retry after delay or select alternative exit node                                                               |
| `0x02` | Busy                    | Exit node is temporarily busy processing requests                                                                                                                                                                                      | Retry after brief exponential backoff delay                                                                     |
| `0x03` | Unacceptable PIX Params | PIX is required, or the PIX parameters or the offered deposit pool are not acceptable; after establishment: [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.11 | Offer different PIX parameters or another deposit pool, or select alternative exit node                         |
| `0x04` | Target Not Admitted     | Exit node does not serve the session target on the offered terms                                                                                                                                                                       | Select alternative exit node                                                                                    |
| `0x05` | Not Resumable           | Exit node cannot resume the session under this pseudonym                                                                                                                                                                               | Open a new session under a fresh pseudonym                                                                      |
| `0x06` | Deposit Not Received    | A deposit owed for a PIX cycle was not received in time                                                                                                                                                                                | See [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) |

- A receiver MUST interpret an unknown code as `0x00`.
- Codes `0x03`, `0x04` and `0x05` are permanent: the entry node SHOULD NOT repeat the same request.
- After establishment, the exit node closes with `0x00`, `0x02`, `0x03` or `0x06`, and the entry node with `0x03` (refused `SsaRequest`) or `0x05`
  (Section 4.14); [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.11 gives
  their meanings.

### 4.6 KeepAlive Message

Either peer MAY send `KeepAlive` to keep an established session from idling out.

```mermaid
packet
title "KeepAlive Message"
+8: "Flags"
+64: "Additional Data"
+32: "Session ID (CBOR, variable-length)"
+32: "..."
```

| Field               | Size     | Description                     | Notes                                     |
| ------------------- | -------- | ------------------------------- | ----------------------------------------- |
| **Flags**           | 1 byte   | Meaning of Additional Data      | See KeepAlive Flags table; `0x00` if none |
| **Additional Data** | 8 bytes  | Flag-dependent options          | Selected by Flags; zero if unused         |
| **Session ID**      | Variable | CBOR-encoded session identifier | MUST match an established session ID      |

#### 4.6.1 KeepAlive Flags

| Value  | Flag Name      | Sent by    | Additional Data                                                                |
| ------ | -------------- | ---------- | ------------------------------------------------------------------------------ |
| `0x01` | BalancerTarget | Entry node | SURB buffer size the entry node wants the exit node to keep                    |
| `0x02` | BalancerState  | Exit node  | Exit node's current estimate of its SURB buffer size                           |
| `0x04` | ManualPing     | Either     | No meaning of its own; marks a keep-alive that was not sent by a SURB balancer |

- Flags `0x01` and `0x02` are mutually exclusive; `0x04` MAY be combined with either.
- Receivers MUST ignore unknown flag bits.
- The exit node SHOULD NOT send `BalancerState` keep-alives or `ForwardReceipts` before it has received a `KeepAlive` without `ManualPing`, the sign
  that the entry node runs a SURB balancer.

### 4.7 SsaCommit Message

The entry node sends `SsaCommit` messages in answer to an `SsaRequest`, to commit to the constant terms of the polynomials of a Session Stealth
Address (SSA); their sum is its SSA commitment
([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.3).

```mermaid
packet
title "SsaCommit Message"
+32: "SsaIndex"
+16: "CoefficientIndex"
+16: "NumPolynomials"
+32: "CommitmentProof (only when CoefficientIndex == 0)"
+32: "CoefficientCommitments (polynomial_index || G, variable-length)"
+32: "Session ID (CBOR, variable-length)"
+32: "..."
```

| Field                      | Size      | Description                                                                                                                       | Notes                                                                                                                                                                                     |
| -------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SsaIndex**               | 4 bytes   | Non-zero index of the SSA being committed                                                                                         | 1-based; MUST NOT be zero                                                                                                                                                                 |
| **CoefficientIndex**       | 2 bytes   | Index of the polynomial coefficient being delivered in this message                                                               | The entry node sends `0` only                                                                                                                                                             |
| **NumPolynomials**         | 2 bytes   | Number of polynomial → coefficient commitment entries in this message                                                             | MUST be between 1 and 16192                                                                                                                                                               |
| **CommitmentProof**        | `K` bytes | Proof of knowledge of the discrete logarithm of the client's SSA commitment                                                       | Present if and only if **CoefficientIndex** is `0`; there is no presence flag, and a message whose two fields disagree MUST be rejected                                                   |
| **CoefficientCommitments** | Variable  | Packed entries, each consisting of `PolynomialIndex` (2 bytes, big-endian) followed by `G` bytes of the commitment representation | Any order within the message; a receiver MUST reject a message that repeats a polynomial index; multiple messages MAY be needed to deliver all polynomials for the same coefficient index |
| **Session ID**             | Variable  | CBOR-encoded session identifier                                                                                                   | MUST match an established session ID                                                                                                                                                      |

- One SSA needs several `SsaCommit` messages; their order of arrival does not matter.
- The entry node sends `CoefficientIndex` `0` only; the exit node MUST ignore a message with another index, without treating it as an error.
- Every message carries the same proof, so that no single lost message strands the SSA; the exit node keeps the first proof it receives
  ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.3).
- The exit node MUST reject the SSA if the proof is missing, malformed, or does not verify against the summed constant-term commitments.
- `G` and `K` follow the curve suite of the PIX parameters word (Section 4.8.1).
- A retransmitted `SsaCommit` (Section 4.8) carries the same commitments and proof as the original.

### 4.8 SsaRequest Message

The exit node sends `SsaRequest` after establishment, as one of two kinds:

- a request for new SSAs: at once if PIX is negotiated, then once per batch;
- a retransmission request for `SsaCommit` parts it did not receive.

```mermaid
packet
title "SsaRequest Message"
+32: "Params"
+32: "DepositData (CBOR, variable-length)"
+16: "NumCommitments"
+32: "Commitments (ssa_index || G, variable-length)"
+16: "NumMissingRuns"
+32: "MissingRuns (ssa_index || first || last, variable-length)"
+32: "Session ID (CBOR, variable-length)"
```

| Field              | Size     | Description                                                                                           | Notes                                                             |
| ------------------ | -------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **Params**         | 4 bytes  | PIX parameters word (Section 4.8.1)                                                                   | MUST equal the word advertised in `StartSession`                  |
| **DepositData**    | Variable | CBOR map from SSA index (unsigned integer) to deposit data (byte string), opaque to this protocol     | One entry per requested SSA; empty map on retransmission          |
| **NumCommitments** | 2 bytes  | Number of entries in Commitments                                                                      | Zero on retransmission                                            |
| **Commitments**    | Variable | Packed entries: `SsaIndex` (4 bytes) followed by `G` bytes of the exit node's SSA commitment          | Ordered by SSA index; a receiver MUST reject a repeated SSA index |
| **NumMissingRuns** | 2 bytes  | Number of entries in MissingRuns                                                                      | Zero on a request for new SSAs                                    |
| **MissingRuns**    | Variable | Packed entries: `SsaIndex` (4 bytes), then first and last `PolynomialIndex` (2 bytes each), inclusive | Constant-term commitments not received                            |
| **Session ID**     | Variable | CBOR-encoded session identifier                                                                       | MUST match an established session ID                              |

- Exactly one of NumCommitments and NumMissingRuns MUST be non-zero.
- A request for new SSAs is the exit node's agreement to the deposit pool the entry node offered; its DepositData is in that pool's format (Section
  4.3.3).
- SSA indices MUST be non-zero.
- The runs of one SSA MUST be ascending and disjoint, with `first <= last < 16192`.
- On a retransmission request, the entry node re-sends the named commitments and MUST NOT make a new deposit; it MAY limit the retransmissions it
  answers per SSA.
- The exit node SHOULD re-send an unanswered `SsaRequest` unchanged; the entry node MUST treat it as a repeat and MUST NOT make a second deposit
  ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.8).

#### 4.8.1 PIX Parameters Word

| Bits   | Field                                                                                                    |
| ------ | -------------------------------------------------------------------------------------------------------- |
| 31..30 | Curve suite: `0` = BabyJubJub (`G` 32 bytes, `K` 64 bytes), `1` = secp256k1 (`G` 33 bytes, `K` 65 bytes) |
| 29..16 | Polynomials per SSA, 1..16192                                                                            |
| 15..8  | Shares per polynomial (polynomial degree + 1), 2..255                                                    |
| 7..0   | Surplus shares per polynomial, 0..255                                                                    |

- The entry node proposes the word in `StartSession`; the exit node echoes it unchanged in every `SsaRequest`.
- The entry node MUST reject an `SsaRequest` whose `Params` differ from its proposal.
- A receiver MUST reject a word with an out-of-range value or an unknown curve suite.

### 4.9 Protocol Flow

```mermaid
sequenceDiagram
    participant Entry
    participant Exit

    Entry->>Exit: StartSession(Challenge, Capabilities, AdditionalData, Target)
    opt No reply yet
        Entry->>Exit: StartSession(same Challenge), repeated (Section 4.15)
    end

    alt Success
        Exit->>Entry: SessionEstablished(Challenge, SessionID)
        Note over Entry,Exit: SessionResumed(Challenge, StreamBase, SessionID) instead, for an accepted resume attempt
        opt UsePIX
            Exit->>Entry: SsaRequest(SessionID, Params, DepositData, ServerCommitments)
            Entry->>Exit: SsaCommit(SessionID, SsaIndex, 0, CommitmentProof, CoefficientCommitments)
            Note over Entry,Exit: [further constant-term SsaCommit messages, each repeating CommitmentProof]
            opt SsaCommit parts lost
                Exit->>Entry: SsaRequest(SessionID, Params, MissingRuns)
                Entry->>Exit: SsaCommit(SessionID, SsaIndex, 0, CommitmentProof, CoefficientCommitments)
            end
        end
        Entry->>Exit: KeepAlive(SessionID)
        Exit->>Entry: KeepAlive(SessionID)
        opt Forward receipts requested
            Exit->>Entry: ForwardReceipts(SessionID, Seq, FirstSeq, Tags)
        end
        Note over Entry,Exit: Session Data Exchange
    else Failure
        Exit->>Entry: SessionError(Challenge, Reason)
    else Timeout
        Note left of Entry: Session establishment failed
    end
```

- The exit node MUST send `SessionEstablished` before its first `SsaRequest`.
- The entry node SHOULD accept an `SsaRequest` that arrives before the `SessionEstablished` it follows.

### 4.10 Protocol Constants

| Constant                      | Value                                    | Description                                                                                                                                                                                      |
| ----------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Protocol Version**          | `0x04`                                   | Current protocol version                                                                                                                                                                         |
| **Establishment Timeout**     | 5 s × (hops + 2) (RECOMMENDED)           | Session establishment timeout; hops = forward + return path hops                                                                                                                                 |
| **Challenge Size**            | 8 bytes                                  | Fixed size for challenge field                                                                                                                                                                   |
| **Session ID Size**           | 10 bytes (11 bytes CBOR-encoded)         | The entry node's pseudonym                                                                                                                                                                       |
| **Additional Data Size**      | 16 bytes                                 | Fixed size for the `StartSession` Additional Data field                                                                                                                                          |
| **Max Payload Length**        | 65535 bytes                              | Maximum message payload size (limited by Length field)                                                                                                                                           |
| **PIX Commitment Repr Size**  | 32 bytes (BabyJubJub), 33 (secp256k1)    | Byte size `G` of the PIX group element commitment representation                                                                                                                                 |
| **PIX Commitment Proof Size** | 64 bytes (BabyJubJub), 65 (secp256k1)    | Byte size `K` of the PIX commitment proof of knowledge                                                                                                                                           |
| **Max SSAs per SsaRequest**   | 2 (RECOMMENDED)                          | An entry node SHOULD accept up to this many SSA commitments in one `SsaRequest`; see [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) |
| **Max Forward Receipt Tags**  | 768                                      | Most tags in one `ForwardReceipts`                                                                                                                                                               |
| **Stream Base Range**         | 1 to 2^31 inclusive                      | Valid `SessionResumed` Stream Base                                                                                                                                                               |
| **Resume Window**             | 60 s (RECOMMENDED)                       | How long an exit node holds a session for resumption after its data stream ends                                                                                                                  |
| **StartSession Repeats**      | +1, +3 and +7 s, at most 3 (RECOMMENDED) | When an entry node repeats an unanswered `StartSession`, measured from the first send                                                                                                            |
| **Answered Repeats**          | 4 (RECOMMENDED)                          | Most repeats of one `StartSession` an exit node answers                                                                                                                                          |

### 4.11 Protocol Rules

| Rule                      | Requirement Level | Description                                                                                                                                                                                                |
| ------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Challenge Generation**  | MUST              | The first challenge under a pseudonym MUST be unpredictable (CSPRNG) and SHOULD leave room below 2^64 for increments; each later challenge under the same pseudonym MUST be greater than every earlier one |
| **Pseudonym Match**       | MUST              | A receiver MUST drop a message whose session ID differs from the pseudonym of the packet that carries it (for a reply over a SURB, the pseudonym the SURB was issued under)                                |
| **Byte Order**            | MUST              | All multi-byte integer fields MUST use network byte order (big-endian)                                                                                                                                     |
| **CBOR Encoding**         | MUST              | Session targets and session IDs MUST use CBOR encoding [02]                                                                                                                                                |
| **Unknown Capabilities**  | MUST              | Senders MUST set unassigned capability bits to zero; receivers MUST ignore them                                                                                                                            |
| **Unknown Codes**         | MUST              | Unknown message types MUST be dropped; unknown `SessionError` reasons MUST be read as `0x00`; unknown `KeepAlive` flag bits and Additional Data bits MUST be ignored                                       |
| **SsaRequest Kind**       | MUST              | Exactly one of Commitments and MissingRuns is non-empty; DepositData MUST be empty on a retransmission request                                                                                             |
| **Payload Limits**        | MUST              | Messages MUST fit within HOPR packet payload limits (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md))                                                                        |
| **PIX Commitment Proof**  | MUST              | `SsaCommit` messages MUST carry the commitment proof if and only if their coefficient index is `0`; the exit node MUST verify it before deriving an SSA deposit address                                    |
| **PIX Parameter Echo**    | MUST              | `SsaRequest` `Params` MUST equal the PIX parameters the entry node advertised in `StartSession`; the entry node MUST reject the request otherwise                                                          |
| **PIX Deposit Pool**      | MUST              | An exit node MUST refuse a `StartSession` with `UsePIX` that offers a deposit pool it does not serve (Section 4.3.3)                                                                                       |
| **Establishment Timeout** | SHOULD            | The establishment timeout SHOULD scale with path length (Section 4.10)                                                                                                                                     |

### 4.12 Example Message Exchanges

Session IDs below are written in the human-readable form of Appendix 1.

#### 4.12.1 Successful Session Establishment

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0x1234567890ABCDEF, target=UdpStream(127.0.0.1:8080))
    X->>E: SessionEstablished(challenge=0x1234567890ABCDEF, session_id=1f2e3d4c5b6a79880a1b)
    E->>X: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
```

#### 4.12.2 Session Establishment Failure

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0xFEDCBA0987654321, target=UdpStream(192.168.1.100:9090))
    X->>E: SessionError(challenge=0xFEDCBA0987654321, reason=0x01)
```

#### 4.12.3 Session Establishment Timeout

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E-xX: StartSession(challenge=0xABCDEF0123456789, target=TcpStream(10.0.0.50:8080))

    rect rgba(255, 0, 0, 0.1)
        Note over E: Establishment timeout expires
    end
```

#### 4.12.4 Long-Running Session with Periodic Keep-Alives

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge, target)
    X->>E: SessionEstablished(challenge, session_id=1f2e3d4c5b6a79880a1b)

    loop As paced by the entry node's SURB balancer
        E->>X: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
    end
```

#### 4.12.5 Session Establishment with PIX incentivization

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0xDEADBEEF, caps=Segmentation+UsePIX+Resumable, target=UdpStream(127.0.0.1:8080))
    X->>E: SessionEstablished(challenge=0xDEADBEEF, session_id=1f2e3d4c5b6a79880a1b)
    X->>E: SsaRequest(session_id=1f2e3d4c5b6a79880a1b, params=[BabyJubJub,4096,32,79], deposit_data={1: D1}, commitments=[ssa#1=G1])
    E->>X: SsaCommit(session_id=1f2e3d4c5b6a79880a1b, ssa_index=1, coeff_index=0, proof=K1, coeffs=[P0:C0, P1:C1, ...])
    Note over E: [further SsaCommit messages until all 4096 constant terms are sent]
    E->>X: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
    X->>E: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
    Note over E,X: Data exchange
```

#### 4.12.6 Session Resumption

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    Note over E,X: Session 1f2e3d4c5b6a79880a1b opened by challenge=0x00000000DEADBEEF, caps=Segmentation+UsePIX+Resumable
    Note over X: Data stream ends and the exit node holds the session for the resume window
    E->>X: StartSession(challenge=0x00000000DEADBEF0, same caps, PIX word and pool id, AdditionalData bit 33 set, target)
    X->>E: SessionResumed(challenge=0x00000000DEADBEF0, stream_base=65602, session_id=1f2e3d4c5b6a79880a1b)
    Note over E,X: Both directions number frames from 65602
```

### 4.13 ForwardReceipts Message

The exit node sends `ForwardReceipts` to tell the entry node which session data packets reached it over the forward path.

```mermaid
packet
title "ForwardReceipts Message"
+32: "Seq"
+32: "FirstSeq"
+16: "Count"
+32: "Tags (Count × 4 bytes)"
+32: "Session ID (CBOR, variable-length)"
```

| Field          | Size            | Description                                                  | Notes                                                                                                                                                              |
| -------------- | --------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`Seq`**      | 4 bytes         | Number of the newest interval covered                        | Intervals are numbered from 1                                                                                                                                      |
| **`FirstSeq`** | 4 bytes         | Number of the oldest interval covered                        | MUST NOT exceed `Seq`                                                                                                                                              |
| **Count**      | 2 bytes         | Number of tags                                               | MUST NOT exceed 768                                                                                                                                                |
| **Tags**       | 4 × Count bytes | One tag per packet received in intervals `FirstSeq` to `Seq` | First 4 bytes of the exit node's (final hop's) `ReplayTag` ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)), read as a big-endian `u32` |
| **Session ID** | Variable        | CBOR-encoded session identifier                              | MUST match an established session ID                                                                                                                               |

#### 4.13.1 Rules

- An entry node MAY request receipts with Additional Data bit 32; it SHOULD do so only if it refills the exit node's SURBs.
- An exit node MUST NOT send receipts unless bit 32 was set; if it was, it SHOULD send them.
- The exit node MUST send receipts over SURBs only; the entry node MUST drop a receipt that did not arrive over a SURB.
- Tags cover the session data packets (application tag `0x02`) of this session that the exit node received over the forward path.
- Each receipt closes the current interval, numbered previous `Seq` + 1, and reports it as `Seq`; it SHOULD repeat as many earlier intervals (from
  `FirstSeq`) as fit in 768 tags.
- If the exit node could not record every tag of an interval, it MUST set that receipt's `Seq` to the previous `Seq` + 3 and `FirstSeq` to `Seq`, so
  that uncovered interval numbers mark unreported packets; a new session's first `Seq` is therefore ≤ 3.
- The exit node MAY send a receipt more than once; receipts can arrive out of order.
- A receiver MUST drop a receipt with `FirstSeq` > `Seq` or Count > 768.
- The exit node MAY withhold receipts while its SURB stock is low, and SHOULD NOT send them before it has received a `KeepAlive` without `ManualPing`
  (Section 4.6.1).

### 4.14 Session Resumption

- Resumption is OPTIONAL: an entry node reconnects under the pseudonym of a PIX session the exit node still holds and continues its PIX state
  ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)).
- Only sessions with `UsePIX` in unreliable mode (bit 3 set, bits 1 and 2 clear; [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)
  Section 4.6) can be resumed.
- An exit node that does not implement resumption ignores bit 33.

Entry node:

- It MUST set `Resumable` (bit 6) in the `StartSession` that opens a session it may resume.
- A resume attempt is a `StartSession` under the session's pseudonym with Additional Data bit 33 set, a new challenge (Section 4.11), and the
  capabilities, PIX parameters word, deposit pool id and Additional Data bit 32 of the held session.
- It SHOULD set bit 33 only while it still holds PIX state for the pseudonym.
- It MUST check `SessionResumed` as Section 4.4.1 states.
- If it receives `SessionEstablished` in answer to a resume attempt, or can no longer continue the held state, it MUST treat the attempt as failed and
  MUST close the session with `SessionError(session ID, NotResumable)`.
- After `NotResumable`, a new session MUST use a fresh pseudonym
  ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.10).

Exit node:

- It MAY hold a session after the entry node ended its data stream, for a resume window (RECOMMENDED 60 s); a held session can also still be live.
- It MUST NOT answer a resume attempt with `SessionEstablished` or open a new session for it.
- It MUST refuse with `NotResumable` unless all of the following hold:
  1. it holds an established session under the pseudonym, with `UsePIX` in unreliable mode;
  2. that session was opened with `Resumable` set;
  3. the attempt's challenge is greater than the challenge that opened the held session's current instance, so that a delayed, abandoned attempt
     cannot take over a newer instance;
  4. the attempt's capabilities, PIX parameters word, deposit pool id and Additional Data bit 32 equal the held session's.
- It MAY refuse a takeover with `NotResumable` or `Busy` for local reasons, e.g. no PIX cycle paid yet.
- On a takeover, the held instance ends, the attempt's challenge opens the new instance, and the exit node answers `SessionResumed` (Section 4.4.1).

### 4.15 Repeated and Unanswered Requests

- The entry node MAY repeat an unanswered `StartSession`; a repeat MUST carry the same challenge and content, and SHOULD carry fresh SURBs and follow
  the schedule of Section 4.10 until the establishment timeout.
- A `StartSession` with the pseudonym and challenge of one the exit node already received is a repeat, for which the exit node MUST NOT open a second
  session:
  - while the original is still being processed, it MAY drop the repeat;
  - once the session is established, it SHOULD answer with the same `SessionEstablished` or `SessionResumed`, up to the limit of Section 4.10.
- The entry node MUST ignore a reply whose challenge it no longer awaits.
- An exit node that holds a session under a pseudonym MUST refuse any other `StartSession` under it:
  - with `NotResumable` if bit 33 is set and Section 4.14 does not apply;
  - with `NotResumable` if bit 33 is clear, the held session uses PIX and the request offers another deposit pool (Section 4.3.3): no repeat of that
    request can succeed while the session is held;
  - with `NoSlotsAvailable` otherwise.
- The exit node MAY leave a refusal unanswered.
- A node MUST NOT answer a malformed message, a message of unknown type, or a message that names no session or request it holds; it drops them.
- The entry node MUST treat a missing reply like a refusal: the attempt fails at the establishment timeout.

## 5. Design Considerations

### 5.1 CBOR Encoding

- Targets and session IDs are CBOR [02], so that their encodings can change without changing the message layout; a HOPR session ID is a 10-byte byte
  string (Appendix 1).

### 5.2 Challenge-Response Design

- The challenge correlates replies with requests and names the session instance it opens; it increases per pseudonym, so that a delayed request cannot
  take over a newer instance (Section 4.14).

### 5.3 Capability Negotiation

- One byte of independent flags; receivers ignore unknown bits (Section 6.1).

### 5.4 Transport Independence

- No ordered or reliable delivery is assumed; repeats and timeouts (Section 4.15) cover loss.

### 5.5 Error Handling

- Error codes separate temporary (Busy), semi-permanent (No Slots Available) and permanent (`0x03`–`0x05`) failures; an exit node may still leave a
  refusal unanswered (Section 4.15).

## 6. Compatibility

### 6.1 Version Compatibility

- This document version (v5.0.0) is not the wire version: the protocol keeps version `0x04` and grows under the additive-extension rule below.
- New message types, error codes, capability bits, `KeepAlive` flags and Additional Data bits MAY be added without a version bump:
  - receivers drop unknown message types, read unknown error codes as `0x00`, and ignore unknown bits;
  - a new message type, or a new meaning a receiver must act on, MUST be sent only after the peer has opted in (e.g. Additional Data bit 32 or 33, or
    capability `Resumable`);
  - new error codes, `KeepAlive` flags, capability bits and Additional Data bits MUST be safe for a receiver to ignore and MAY be sent to any peer.
- The deposit pool id (Section 4.3.3) is the one exception: a receiver that ignores it serves pool `0` whatever was offered, and no reply shows which
  pool it serves. Only the zero value is safe to send to any peer. The registry therefore MUST NOT assign another id while exit nodes that predate the
  pool id can still be reached.
- Any other change MUST use a new version number.
- Implementations MUST reject messages with unknown or unsupported version numbers.
- Version negotiation is out of scope.
- Version history:
  - `0x04` extended the `StartSession` Additional Data to 16 bytes; added since under the additive-extension rule: `ForwardReceipts`,
    `SessionResumed`, error codes `0x05`–`0x06`, capability bit 6, `KeepAlive` flag `0x04` and Additional Data bits 41..0.
  - `0x03` added the `SsaCommit` and `SsaRequest` messages for PIX incentivization and the `SessionError` identifier type; deposit data and
    retransmission requests in `SsaRequest` came later under `0x03`.
  - `0x02` is the version prior to PIX.

### 6.2 Transport Requirements

- The protocol requires a bidirectional communication channel between entry and exit nodes.
- No assumptions are made about message ordering; messages may arrive out of order.
- No assumptions are made about reliability; repeats and timeouts (Section 4.15) cover loss.
- Compatible with any transport that provides packet delivery (e.g., UDP, HOPR packets, QUIC, WebSockets).
- Designed for the HOPR mixnet but not limited to it; the protocol can be deployed over other privacy-preserving or traditional networks.

### 6.3 Integration with HOPR Session Data Protocol

- The session start protocol establishes sessions that are subsequently used by the session data protocol
  ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)) for reliable and unreliable data transmission.
- Session data travels with application tag `0x02` ([RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)) and belongs to the
  session whose pseudonym its packets carry (Appendix 1).
- After a resumption, both directions number their frames from the Stream Base (Section 4.4.1).
- The two protocols operate independently: session start handles handshake and lifecycle, while session data handles message transmission.
- Session establishment MUST complete successfully before data transmission can begin.

## 7. Security Considerations

### 7.1 Protocol Security

- The session start protocol provides NO encryption or authentication by itself.
- Security properties (confidentiality, integrity, authenticity) MUST be provided by the underlying transport layer.
- The session ID is the entry node's pseudonym; the entry node MUST draw a new session's pseudonym at random
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).
- The first challenge under a pseudonym MUST be unpredictable to prevent prediction and replay attacks.

### 7.2 Attack Vectors

Without adequate transport-level security:

- **Replay attacks**: Captured `StartSession` messages can be replayed; transport-level encryption and authentication mitigate this.
- **Man-in-the-middle attacks**: The protocol alone does not prevent an active attacker from modifying messages; transport-level security is required.
- **Information disclosure**: Session targets may expose service information (e.g., destination addresses) if not encrypted at the transport layer.
- **Resource exhaustion**: Floods of `StartSession` messages can exhaust session slots; rate limiting is essential, and refusals MAY go unanswered
  (Section 4.15).
- **Session hijacking**: A guessed or leaked pseudonym lets an attacker send control messages for the session; pseudonyms MUST be random.
- **Session takeover**: A resume attempt is authorised by the pseudonym alone, so whoever knows it can take over a session the exit node holds for
  resumption; a resume secret is future work (Section 8).
- **Deposit pool mismatch**: The exit node's agreement to the offered deposit pool is implicit (Section 4.3.3). An entry node that offered a pool to
  an exit node that ignores the pool id would deposit into a pool that exit node does not watch; the registry rule of Section 6.1 prevents this.
- **Stale errors**: A `SessionError` identified by session ID cannot name the instance, so a delayed one can close a successor instance under the same
  pseudonym; errors to a `Resumable` entry node are identified by challenge for this reason.

### 7.3 Mitigation Strategies

Implementations SHOULD employ the following strategies:

- **Transport-level security**: Use HOPR packet encryption ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)) or other
  transport-level encryption and authentication.
- **Rate limiting**: Limit incoming `StartSession` messages, per peer or globally.
- **Unpredictable session identifiers**: Draw each new session's pseudonym at random.
- **Session timeouts**: Expire idle sessions; keep-alives keep active ones.
- **Challenge expiration**: Expire a pending challenge at the establishment timeout, to limit the window for replay attacks.

## 8. Future Work

Potential areas for future protocol enhancements include:

- **Session parameter renegotiation**: Mechanisms to renegotiate session parameters (capabilities, targets) without tearing down and re-establishing
  the session.
- **Performance optimisations**: Techniques to reduce session establishment latency for high-frequency session creation scenarios, such as session
  pooling or 0-RTT establishment.
- **Enhanced capability negotiation**: More sophisticated capability negotiation mechanisms, including capability versioning and feature discovery.
- **Heartbeat and health monitoring**: Enhanced keep-alive mechanisms that can carry health status information or quality-of-service metrics.
- **Resume authentication**: Binding a resume attempt to a secret of the original entry node. The reserved Additional Data bits 63..42 are too few for
  it, so it needs a wider Additional Data or a field of its own, under a new protocol version.
- **Sealed targets**: Specifying the encryption of `Sealed` session targets (Section 4.3.2).

## 9. Implementation Notes

Informative implementation guidance is in Appendix 2.

## 10. Appendix 1

Within HOPR, the session ID is the entry node's 10-byte packet pseudonym ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)):

- The entry node uses one pseudonym for all packets of a session, for the session's whole life.
- CBOR encoding: a byte string of length 10, 11 bytes in all (`0x4A` ‖ pseudonym).
- Human-readable form: 20 lowercase hexadecimal digits, e.g. `1f2e3d4c5b6a79880a1b`.
- Start messages use application tag `0x01`, and session data uses tag `0x02` for every session
  ([RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)).
- A receiver assigns session data to a session by the pseudonym of the packet that carries it, not by tag; on the entry node, a packet that arrives
  over a SURB belongs to the pseudonym the SURB was issued under.

## 11. Appendix 2 (informative)

Implementation guidance; not required for interoperability.

- **Pending-request state**: The challenge can key the state of pending requests, e.g. in a hash table.
- **Forward receipt cadence**: hoprnet sends a receipt once 50 tags are pending and 250 ms have passed since the previous one, and at once when 192
  tags are pending.
- **Testing**: cover target encodings (IPv4, IPv6, DNS names, service IDs), packet loss and delay, challenge correlation and duplicates, capability
  combinations including unknown bits, CBOR round trips of session IDs and targets, and every error code.

## 12. Update Log

- v5.0.0 (2026-12-15): Follows hoprnet master 85566e47e2. The session ID is the entry node's pseudonym. Added `ForwardReceipts`, `SessionResumed` and
  resumption, error codes `0x05`–`0x06`, capability `Resumable`, `KeepAlive` flag `ManualPing`, Additional Data bits 33..0, the session target schema,
  repeat and silent-drop rules, and the additive-extension rule (the wire version stays `0x04`). `SsaCommit` carries constant terms only. Unknown
  capability bits are now ignored. Corrected the version history. Moved implementation guidance to Appendix 2.
- v5.1.0 (2026-12-17): Follows hoprnet master 46909e5f7e. Additional Data bits 41..34 carry the PIX deposit pool id (Section 4.3.3): an exit node
  refuses a pool it does not serve with `UnacceptablePixParams`, and its request for new SSAs is its agreement to the offered pool. A `StartSession`
  that offers another pool under a pseudonym with a held PIX session is refused with `NotResumable` (Section 4.15). Bits 63..42 stay reserved; the
  resume secret no longer fits them.

## 13. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Bormann, C. & Hoffman, P. (2013). [Concise Binary Object Representation (CBOR)](https://datatracker.ietf.org/doc/html/rfc7049). _IETF RFC 7049_.
