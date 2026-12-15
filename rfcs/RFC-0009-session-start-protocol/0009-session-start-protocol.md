# RFC-0009: Session Start Protocol

- **RFC Number:** 0009
- **Title:** Session Start Protocol
- **Status:** Finalised
- **Author(s):** Tino Breddin (@tolbrino), Lukas Pohanka (@NumberFour8)
- **Created:** 2025-08-20
- **Updated:** 2026-12-15
- **Version:** v5.0.0 (Finalised)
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

The session start protocol operates independently of the session data protocol ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)),
which handles actual data transmission once a session has been established. This separation allows the handshake mechanism to evolve independently
from data transfer protocols.

## 2. Motivation

The HOPR mixnet requires a standardised mechanism for establishing communication sessions between nodes. While the session data protocol
([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)) handles reliable and unreliable data transmission, a complementary protocol is
needed for session initialisation. The session start protocol addresses the following requirements:

1. **Session establishment**: Provide a handshake mechanism to initiate sessions with capability negotiation, allowing peers to agree on session
   parameters before data exchange begins.

2. **Session identification**: Enable exchange of unique session identifiers and target endpoints, ensuring both peers can correctly route subsequent
   messages.

3. **Lifecycle management**: Define clear state transitions for session establishment, including timeout handling and graceful error reporting.

4. **Error handling**: Provide structured error reporting for common failure scenarios (e.g., resource exhaustion, busy nodes), enabling intelligent
   retry logic.

5. **Liveness maintenance**: Support keep-alive mechanisms to maintain long-lived sessions and detect peer failures.

The session start protocol is intentionally lightweight and transport-agnostic, making it suitable for use over various packet-based transports while
being optimised for the HOPR mixnet.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series. Additionally, this document defines the following session start protocol-specific terms:

- **challenge**: A 64-bit unsigned integer, big-endian, that correlates a `StartSession` with its reply and identifies the session instance it opens.
  Section 4.11 states how it is chosen.

- **session target**: The destination or purpose of a session, typically representing an address or service identifier. Session targets are encoded
  using CBOR format [02] (Section 4.3.2).

- **session capabilities**: A bitmap of session features and options negotiated during session establishment. The capabilities field enables peers to
  agree on optional protocol features. Senders MUST set unassigned bits to zero; receivers ignore them.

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

The session start protocol operates at version 4 and defines eight message types that manage the complete lifecycle of session establishment and
maintenance:

1. **StartSession**: Initiates a new session, carrying the challenge, target endpoint, and capability flags.
2. **SessionEstablished**: Confirms a successful session establishment, returning the original challenge and the session ID.
3. **SsaCommit**: Client's message delivering coefficient commitments to establish Session Stealth Addresses (SSA) as part of the PIX incentivization
   exchange.
4. **SsaRequest**: Server's message requesting new SSAs, or retransmission of missing `SsaCommit` parts, as part of the PIX incentivization exchange.
5. **SessionError**: Reports a failure with a specific error code, identified by a challenge or by the session ID.
6. **KeepAlive**: Maintains session liveness by periodically signalling that the session is still active.
7. **ForwardReceipts**: Reports to the entry node which session packets reached the exit node (Section 4.13).
8. **SessionResumed**: Confirms that the exit node took over a session it held, in answer to a resume attempt (Section 4.14).

The protocol uses HOPR packets as the underlying transport mechanism and supports both successful and failed session establishment scenarios. All
multi-byte integer fields use network byte order (big-endian) encoding to ensure consistent interpretation across different architectures and
implementations.

- Start messages are carried as application data with tag `0x01`
  ([RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)).
- The entry node MUST attach SURBs to every `StartSession`, since the exit node sends all its messages over SURBs
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).

### 4.2 Message Format

All session start protocol messages share a common header structure that enables protocol versioning, message type discrimination, and variable-length
payloads:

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

All multi-byte integer fields and values in the session start protocol MUST be encoded and interpreted in network byte order (big-endian). This
applies to the following fields:

**Protocol message fields:**

- **Length** field (2 bytes) in the common message format
- **Challenge** field (8 bytes) in `StartSession`, `SessionEstablished`, `SessionResumed`, and `SessionError` messages
- **Additional Data** field (16 bytes) in `StartSession` messages
- **Additional Data** field (8 bytes) in `KeepAlive` messages
- **Stream Base** field (4 bytes) in `SessionResumed` messages
- **`Seq`**, **`FirstSeq`**, **Count** and **Tags** fields in `ForwardReceipts` messages
- All integer fields of `SsaCommit` and `SsaRequest` messages
- Any future numeric fields added to the protocol

This requirement ensures consistent interpretation across different architectures (e.g., x86, ARM, RISC-V) and prevents interoperability issues
between implementations.

### 4.3 StartSession Message

The `StartSession` message initiates a new session with a remote peer. The entry node sends this message to request session establishment, specifying
the desired target endpoint and capability flags.

```mermaid
packet
title "StartSession Message"
+64: "Challenge"
+8: "Capabilities"
+128: "Additional Data"
+56: "Target (CBOR, variable-length)"
+32: "..."
```

| Field               | Size     | Description                                | Notes                                         |
| ------------------- | -------- | ------------------------------------------ | --------------------------------------------- |
| **Challenge**       | 8 bytes  | Challenge for correlating responses        | See Section 4.11                              |
| **Capabilities**    | 1 byte   | Session capabilities bitmap                | See Capability Flags table                    |
| **Additional Data** | 16 bytes | Capability-dependent options               | See Additional Data table; all zero if unused |
| **Target**          | Variable | CBOR-encoded session target                | See Section 4.3.2                             |

Additional Data layout (bit 127 is the most significant):

| Bits    | Content                                                                                                  |
| ------- | -------------------------------------------------------------------------------------------------------- |
| 127..96 | PIX parameters word (Section 4.8.1) if `UsePIX` is set, otherwise zero                                   |
| 95..64  | Desired SURB buffer size if `NoRateControl` is unset, otherwise zero; zero means not announced           |
| 63..34  | Reserved for a resume secret [03]; MUST be zero, ignored by receivers                                    |
| 33      | Resume attempt (Section 4.14)                                                                            |
| 32      | Forward receipts requested (Section 4.13)                                                                |
| 31..0   | Entry node's session idle timeout in whole seconds; zero means not announced                             |

- Receivers MUST ignore Additional Data bits they do not know.
- If no SURB buffer size is announced, the exit node uses a local default.
- An exit node that sends periodic `BalancerState` keep-alives on an idle session SHOULD send one at least every quarter of the announced idle
  timeout, so that the entry node's session does not idle out.

#### 4.3.1 Capability Flags

Bits are numbered from the least significant bit of the capabilities byte.

| Bit | Flag Name          | Description                                                                         |
| --- | ------------------ | ----------------------------------------------------------------------------------- |
| 0   | NoDelay            | Disable packet buffering. Set together with bit 3                                   |
| 1   | RetransmissionNack | NACK-based frame retransmission. Set together with bit 3                            |
| 2   | RetransmissionAck  | ACK-based frame retransmission. Set together with bit 3                             |
| 3   | Segmentation       | Frame segmentation and reassembly                                                   |
| 4   | NoRateControl      | Disable SURB-based egress rate control; applies to the exit node only               |
| 5   | UsePIX             | Use the PIX incentivization protocol for this session                               |
| 6   | `Resumable`          | The entry node implements resumption (Section 4.14). Set only together with bit 5   |
| 7   | Reserved           | MUST be zero                                                                        |

Setting both bits 1 and 2 selects combined ACK- and NACK-based retransmission. A receiver MUST ignore capability bits it does not know. It MUST drop a
`StartSession` whose known bits form an invalid combination (bit 0, 1 or 2 without bit 3) as malformed.

When bit 5 is set, the exit node MUST either accept the PIX parameters carried in Additional Data or reject the session with `UnacceptablePixParams`;
see [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.7.

#### 4.3.2 Session Target

In HOPR, the target is a CBOR [02] value of the form below. Each enumeration is a map with one entry whose key is the variant name as a text
string.

```text
Target   = { "UdpStream": Host } / { "TcpStream": Host } / { "ExitNode": uint }  ; service ID, u32
Host     = { "Plain": IpOrHost } / { "Sealed": [* uint] }                        ; bytes as an array of u8
IpOrHost = { "Dns": [tstr, uint] } / { "Ip": SockAddr }                          ; DNS name and u16 port
SockAddr = { "V4": [[4*4 uint], uint] } / { "V6": [[16*16 uint], uint] }         ; address octets and u16 port
```

- `ExitNode` names a service local to the exit node; it cannot be sealed.
- `Sealed` is reserved for a host encrypted to the exit node. This version does not specify the encryption; entry nodes SHOULD NOT send it.

### 4.4 SessionEstablished Message

The `SessionEstablished` message confirms successful session establishment. The exit node sends this message in response to a valid `StartSession`
request, echoing the session ID that will be used for all subsequent communication in this session.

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

| Field                  | Size     | Description                                               | Notes                                              |
| ---------------------- | -------- | --------------------------------------------------------- | -------------------------------------------------- |
| **Original Challenge** | 8 bytes  | Challenge of the resume attempt                           | MUST exactly match the challenge of the attempt    |
| **Stream Base**        | 4 bytes  | First frame ID of the resumed session, in both directions | 1 to 2^31 inclusive                                |
| **Session ID**         | Variable | CBOR-encoded session identifier                           | MUST equal the pseudonym the attempt was sent under |

- The exit node MUST choose a Stream Base above every frame ID the held session's stream has used in either direction.
- Both directions of the resumed session number their frames from the Stream Base
  ([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)).
- The entry node MUST reject a `SessionResumed` if any of the following holds:
  - its session ID differs from the entry node's pseudonym;
  - the Stream Base is 0 or greater than 2^31;
  - the entry node made no resume attempt with this challenge;
  - the session's capabilities do not select the stateless socket (bit 3 set, bits 1 and 2 clear).

### 4.5 SessionError Message

The `SessionError` message reports a refusal or closes a session. The receiver fails the pending request or closes the session, and does not reply.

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

| Code   | Name                    | Description                                                      | Recommended Action                                                                                                       |
| ------ | ----------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `0x00` | Unknown Error           | Unspecified error condition                                      | Retry with different parameters or select alternative exit node                                                          |
| `0x01` | No Slots Available      | Exit node has no available session slots                         | Retry after delay or select alternative exit node                                                                        |
| `0x02` | Busy                    | Exit node is temporarily busy processing requests                | Retry after brief exponential backoff delay                                                                              |
| `0x03` | Unacceptable PIX Params | PIX is required, or the PIX parameters are not acceptable        | Offer different PIX parameters or select alternative exit node                                                           |
| `0x04` | Target Not Admitted     | Exit node does not serve the session target on the offered terms | Select alternative exit node                                                                                             |
| `0x05` | `NotResumable`            | Exit node cannot resume the session under this pseudonym         | Open a new session under a fresh pseudonym                                                                               |
| `0x06` | Deposit Not Received    | A deposit owed for a PIX cycle was not received in time          | See [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)        |

- A receiver MUST interpret an unknown code as `0x00`.
- Codes `0x03`, `0x04` and `0x05` are permanent: the entry node SHOULD NOT repeat the same request.

Meaning of a code that closes an established session:

| Code   | Sent by    | Meaning                                                                                                                  |
| ------ | ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| `0x00` | Exit node  | Any other failure, e.g. an SSA commitment without a valid proof                                                          |
| `0x02` | Exit node  | A transient local failure, e.g. deposit data not ready in time, or a taken-over session that could not be handed on      |
| `0x03` | Exit node  | The exit node has no deposit data for the session                                                                        |
| `0x03` | Entry node | The entry node refuses an `SsaRequest`                                                                                   |
| `0x05` | Entry node | The entry node received `SessionEstablished` in answer to a resume attempt (Section 4.14)                               |
| `0x06` | Exit node  | A deposit owed for a PIX cycle was not received in time                                                                  |

### 4.6 KeepAlive Message

The `KeepAlive` message maintains session liveness. Either peer can send this message periodically to signal that the session is still active and
prevent session timeout. The frequency of keep-alive messages depends on the session timeout policy of the peers.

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

| Value  | Flag Name      | Sent by    | Additional Data                                                                   |
| ------ | -------------- | ---------- | --------------------------------------------------------------------------------- |
| `0x01` | BalancerTarget | Entry node | SURB buffer size the entry node wants the exit node to keep                       |
| `0x02` | BalancerState  | Exit node  | Exit node's current estimate of its SURB buffer size                              |
| `0x04` | ManualPing     | Either     | No meaning of its own; marks a keep-alive that was not sent by a SURB balancer    |

- Flags `0x01` and `0x02` are mutually exclusive; `0x04` MAY be combined with either.
- Receivers MUST ignore unknown flag bits.
- The exit node SHOULD NOT send `BalancerState` keep-alives or `ForwardReceipts` before it has received a `KeepAlive` without `ManualPing`, the sign
  that the entry node runs a SURB balancer.

### 4.7 SsaCommit Message

The `SsaCommit` message delivers the client's commitments to polynomial coefficients that, when summed for a given SSA index, form the client's
commitment to a Session Stealth Address (SSA). It is sent by the entry node after session establishment, in response to an `SsaRequest`.

A single SSA commitment requires multiple `SsaCommit` messages, because the total set of coefficient commitments (across all polynomials) far exceeds
the space available in one HOPR packet. All messages with coefficient index `0` (the constant term / polynomial offset) are delivered first; summing
those commitments across all polynomials yields the client's SSA commitment. The remaining coefficients follow, emitted a block of polynomials at a
time so that individual polynomials become fully committed progressively rather than all at the end. The ordering within each phase is described in
[RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) Section 2.3.3; the receiver does not
depend on it for correctness.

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

| Field                      | Size      | Description                                                                                                                       | Notes                                                                                                                                                                              |
| -------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SsaIndex**               | 4 bytes   | Non-zero index of the SSA being committed                                                                                         | 1-based; MUST NOT be zero                                                                                                                                                          |
| **CoefficientIndex**       | 2 bytes   | Index of the polynomial coefficient being delivered in this message                                                               | 0-based; all messages sharing the same SsaIndex and CoefficientIndex belong to the same batch                                                                                      |
| **NumPolynomials**         | 2 bytes   | Number of polynomial → coefficient commitment entries in this message                                                             | MUST be between 1 and 16192                                                                                                                                                        |
| **CommitmentProof**        | `K` bytes | Proof of knowledge of the discrete logarithm of the client's SSA commitment                                                       | Present if and only if **CoefficientIndex** is `0`; there is no presence flag, and a message whose two fields disagree MUST be rejected                                            |
| **CoefficientCommitments** | Variable  | Packed entries, each consisting of `PolynomialIndex` (2 bytes, big-endian) followed by `G` bytes of the commitment representation | Any order within the message; a receiver MUST reject a message that repeats a polynomial index; multiple messages MAY be needed to deliver all polynomials for the same coefficient index |
| **Session ID**             | Variable  | CBOR-encoded session identifier                                                                                                   | MUST match an established session ID                                                                                                                                               |

Every message with coefficient index `0` carries the same proof, so that no single lost message can strand an otherwise recoverable SSA; the receiver
keeps the first valid proof it sees. Because the proof consumes payload, messages of that first pass carry fewer coefficient commitments than the
rest.

The sizes of `G` (PIX group representation) and `K` (PIX commitment proof) are determined by the curve suite in the PIX parameters word (Section
4.8.1); see [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md). The exit node MUST reject the
SSA if the proof is missing, malformed, or does not verify against the summed constant-term commitments.

In constant-term mode (RFC-0012 Section 2.3.3), which HOPR uses, every `SsaCommit` has `CoefficientIndex` `0`. A retransmitted `SsaCommit` (Section
4.8) carries the same commitments and proof as the original.

### 4.8 SsaRequest Message

The `SsaRequest` message is sent by the exit node after session establishment. It either requests commitments to one or more new Session Stealth
Addresses (SSAs), immediately if PIX is negotiated and subsequently for each new batch, or requests retransmission of `SsaCommit` parts that the exit
node did not receive.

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

| Field              | Size     | Description                                                                                           | Notes                                                              |
| ------------------ | -------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Params**         | 4 bytes  | PIX parameters word (Section 4.8.1)                                                                   | MUST equal the word advertised in `StartSession`                   |
| **DepositData**    | Variable | CBOR map from SSA index (unsigned integer) to deposit data (byte string), opaque to this protocol     | One entry per requested SSA; empty map on retransmission           |
| **NumCommitments** | 2 bytes  | Number of entries in Commitments                                                                      | Zero on retransmission                                             |
| **Commitments**    | Variable | Packed entries: `SsaIndex` (4 bytes) followed by `G` bytes of the exit node's SSA commitment          | Ordered by SSA index; a receiver MUST reject a repeated SSA index |
| **NumMissingRuns** | 2 bytes  | Number of entries in MissingRuns                                                                      | Zero on a request for new SSAs                                     |
| **MissingRuns**    | Variable | Packed entries: `SsaIndex` (4 bytes), then first and last `PolynomialIndex` (2 bytes each), inclusive | Constant-term commitments not received                             |
| **Session ID**     | Variable | CBOR-encoded session identifier                                                                       | MUST match an established session ID                               |

Exactly one of NumCommitments and NumMissingRuns MUST be non-zero. SSA indices MUST be non-zero. The runs of one SSA MUST be ascending and disjoint,
with `first <= last < 16192`.

On a retransmission request, the entry node re-sends the named commitments in `SsaCommit` messages and MUST NOT make a new deposit. It MAY limit the
number of retransmissions it answers per SSA.

The exit node MAY re-send an unanswered `SsaRequest` unchanged; the entry node MUST treat it as a repeat and MUST NOT make a second deposit for it
([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)).

#### 4.8.1 PIX Parameters Word

| Bits   | Field                                                                                                    |
| ------ | -------------------------------------------------------------------------------------------------------- |
| 31..30 | Curve suite: `0` = BabyJubJub (`G` 32 bytes, `K` 64 bytes), `1` = secp256k1 (`G` 33 bytes, `K` 65 bytes) |
| 29..16 | Polynomials per SSA, 1..16192                                                                            |
| 15..8  | Shares per polynomial (polynomial degree + 1), 2..255                                                    |
| 7..0   | Surplus shares per polynomial, 0..255                                                                    |

These values are not chosen by the exit node. They are proposed by the entry node in the `Additional Data` field of `StartSession` and, if accepted,
echoed back unchanged in every `SsaRequest`. The entry node MUST reject an `SsaRequest` whose `Params` differ from what it proposed. A receiver MUST
reject a word with an out-of-range value or an unknown curve suite.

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

The exit node MUST send `SessionEstablished` before its first `SsaRequest`. The entry node SHOULD accept an `SsaRequest` that arrives before the
`SessionEstablished` it follows.

### 4.10 Protocol Constants

| Constant                      | Value                                         | Description                                                                                                                                                 |
| ----------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Protocol Version**          | `0x04`                                        | Current protocol version                                                                                                                                    |
| **Establishment Timeout**     | 5 s × (hops + 2) (RECOMMENDED)                | Session establishment timeout; hops = forward + return path hops                                                                                            |
| **Challenge Size**            | 8 bytes                                       | Fixed size for challenge field                                                                                                                              |
| **Session ID Size**           | 10 bytes (11 bytes CBOR-encoded)              | The entry node's pseudonym                                                                                                                                  |
| **Additional Data Size**      | 16 bytes                                      | Fixed size for the `StartSession` Additional Data field                                                                                                     |
| **Max Payload Length**        | 65535 bytes                                   | Maximum message payload size (limited by Length field)                                                                                                      |
| **PIX Commitment Repr Size**  | 32 bytes (BabyJubJub), 33 (secp256k1)         | Byte size `G` of the PIX group element commitment representation                                                                                            |
| **PIX Commitment Proof Size** | 64 bytes (BabyJubJub), 65 (secp256k1)         | Byte size `K` of the PIX commitment proof of knowledge                                                                                                      |
| **Max SSAs per SsaRequest**   | 2 (RECOMMENDED)                               | An entry node SHOULD accept up to this many SSA commitments in one `SsaRequest`; see [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) |
| **Max Forward Receipt Tags**  | 768                                           | Most tags in one `ForwardReceipts`                                                                                                                          |
| **Stream Base Range**         | 1 to 2^31 inclusive                           | Valid `SessionResumed` Stream Base                                                                                                                          |
| **Resume Window**             | 60 s (RECOMMENDED)                            | How long an exit node holds a session for resumption after its data plane ends                                                                              |
| **StartSession Repeats**      | +1, +3 and +7 s, at most 3 (RECOMMENDED)      | When an entry node repeats an unanswered `StartSession`, measured from the first send                                                                       |
| **Answered Repeats**          | 4 (RECOMMENDED)                               | Most repeats of one `StartSession` an exit node answers                                                                                                     |

### 4.11 Protocol Rules

| Rule                            | Requirement Level | Description                                                                                                                                                                                       |
| ------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Challenge Generation**        | MUST              | The first challenge under a pseudonym MUST be unpredictable (CSPRNG) and SHOULD leave room below 2^64 for increments; each later challenge under the same pseudonym MUST be greater than every earlier one |
| **Session ID**                  | MUST              | The session ID MUST be the entry node's pseudonym; the exit node MUST echo it                                                                                                                     |
| **Pseudonym Match**             | MUST              | A receiver MUST drop a message whose session ID differs from the pseudonym of the packet that carries it (for a reply over a SURB, the pseudonym the SURB was issued under)                        |
| **Byte Order**                  | MUST              | All multi-byte integer fields MUST use network byte order (big-endian)                                                                                                                            |
| **CBOR Encoding**               | MUST              | Session targets and session IDs MUST use CBOR encoding [02]                                                                                                                                       |
| **Unknown Capabilities**        | MUST              | Senders MUST set unassigned capability bits to zero; receivers MUST ignore them                                                                                                                   |
| **Unknown Codes**               | MUST              | Unknown message types MUST be dropped; unknown `SessionError` reasons MUST be read as `0x00`; unknown `KeepAlive` flag bits and Additional Data bits MUST be ignored                             |
| **SsaRequest Kind**             | MUST              | Exactly one of Commitments and MissingRuns is non-empty; DepositData MUST be empty on a retransmission request                                                                                    |
| **Payload Limits**              | MUST              | Messages MUST fit within HOPR packet payload limits (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md))                                                               |
| **PIX Coefficient Index Order** | MUST              | `SsaCommit` messages with coefficient index `0` (constant terms) MUST be sent before any message with a higher coefficient index                                                                  |
| **PIX Commitment Proof**        | MUST              | `SsaCommit` messages MUST carry the commitment proof if and only if their coefficient index is `0`; the exit node MUST verify it before deriving an SSA deposit address                           |
| **PIX Parameter Echo**          | MUST              | `SsaRequest` `Params` MUST equal the PIX parameters the entry node advertised in `StartSession`; the entry node MUST reject the request otherwise                                                 |
| **Repeats**                     | MUST              | An exit node MUST NOT open a second session for a repeated `StartSession` (Section 4.15)                                                                                                          |
| **Silent Drops**                | MUST              | Malformed messages, messages of unknown type and messages naming no local session or request MUST NOT be answered                                                                                 |
| **Keep-Alive Frequency**        | SHOULD            | `KeepAlive` messages SHOULD be sent periodically to maintain long-lived sessions                                                                                                                  |
| **Error Handling**              | MUST              | Implementations MUST handle all defined error conditions gracefully                                                                                                                               |
| **Timeout Configuration**       | SHOULD            | Session establishment timeouts SHOULD be configurable and scale with path length                                                                                                                  |

### 4.12 Example Message Exchanges

Session IDs below are written in the human-readable form of Appendix 1.

#### 4.12.1 Successful Session Establishment

Complete successful session establishment with immediate keep-alive:

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0x1234567890ABCDEF, target=UdpStream(127.0.0.1:8080))
    X->>E: SessionEstablished(challenge=0x1234567890ABCDEF, session_id=1f2e3d4c5b6a79880a1b)
    E->>X: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
```

#### 4.12.2 Session Establishment Failure

Session establishment failing due to resource exhaustion:

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0xFEDCBA0987654321, target=UdpStream(192.168.1.100:9090))
    X->>E: SessionError(challenge=0xFEDCBA0987654321, reason=0x01)
```

#### 4.12.3 Session Establishment Timeout

Session establishment with no response from exit node, resulting in timeout:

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

Maintaining an established session over time:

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

Full session establishment including the PIX exchange where the exit node delivers SSA commitments via `SsaRequest` and the entry node responds with
coefficient commitments via `SsaCommit` messages:

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0xDEADBEEF, caps=Segmentation+UsePIX+Resumable, target=UdpStream(127.0.0.1:8080))
    X->>E: SessionEstablished(challenge=0xDEADBEEF, session_id=1f2e3d4c5b6a79880a1b)
    X->>E: SsaRequest(session_id=1f2e3d4c5b6a79880a1b, params=[BabyJubJub, polys=4096, shares=32, surplus=79], deposit_data={1: D1}, commitments=[ssa#1=G1])
    E->>X: SsaCommit(session_id=1f2e3d4c5b6a79880a1b, ssa_index=1, coeff_index=0, proof=K1, coeffs=[P0:C0, P1:C1, ...])
    Note over E: [further SsaCommit messages until all 4096 constant terms are sent]
    E->>X: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
    X->>E: KeepAlive(session_id=1f2e3d4c5b6a79880a1b)
    Note over E,X: Data exchange
```

#### 4.12.6 Session Resumption

The entry node reconnects to a PIX session that the exit node still holds:

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    Note over E,X: Session 1f2e3d4c5b6a79880a1b opened by challenge=0x00000000DEADBEEF, caps=Segmentation+UsePIX+Resumable
    Note over X: Data plane ends; the exit node holds the session for the resume window
    E->>X: StartSession(challenge=0x00000000DEADBEF0, same caps and PIX word, AdditionalData bit 33 set, target)
    X->>E: SessionResumed(challenge=0x00000000DEADBEF0, stream_base=65602, session_id=1f2e3d4c5b6a79880a1b)
    Note over E,X: Both directions number frames from 65602
```

#### 4.12.7 Repeated StartSession

The first reply is lost; the exit node answers the repeat without opening a second session:

```mermaid
sequenceDiagram
    participant E as Entry Node
    participant X as Exit Node

    E->>X: StartSession(challenge=0x0123456789ABCDEF, target)
    X-xE: SessionEstablished(challenge=0x0123456789ABCDEF, session_id=1f2e3d4c5b6a79880a1b)
    Note over E: No reply after 1 s
    E->>X: StartSession(challenge=0x0123456789ABCDEF, target), fresh SURBs
    Note over X: Repeat of an established session
    X->>E: SessionEstablished(challenge=0x0123456789ABCDEF, session_id=1f2e3d4c5b6a79880a1b)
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

| Field          | Size            | Description                                                | Notes                                                                                                                      |
| -------------- | --------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **`Seq`**        | 4 bytes         | Number of the newest interval covered                      | Intervals are numbered from 1                                                                                              |
| **`FirstSeq`**   | 4 bytes         | Number of the oldest interval covered                      | MUST NOT exceed `Seq`                                                                                                        |
| **Count**      | 2 bytes         | Number of tags                                             | MUST NOT exceed 768                                                                                                        |
| **Tags**       | 4 × Count bytes | One tag per packet received in intervals `FirstSeq` to `Seq`   | First 4 bytes of the packet's `ReplayTag` ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md))     |
| **Session ID** | Variable        | CBOR-encoded session identifier                            | MUST match an established session ID                                                                                       |

#### 4.13.1 Rules

- An entry node MAY request receipts by setting Additional Data bit 32 in `StartSession`. It SHOULD do so only if it refills the exit node's SURBs.
- An exit node MUST NOT send receipts unless bit 32 was set. If it was, the exit node SHOULD send them.
- The exit node MUST send receipts over SURBs only. The entry node MUST drop a receipt that did not arrive over a SURB.
- Tags cover the session data packets (application tag `0x02`) of this session that the exit node received over the forward path.
- Each receipt closes the exit node's current interval and reports it as `Seq`. It also repeats the tags of the earlier intervals from `FirstSeq`
  on; the exit node SHOULD repeat as many as fit in 768 tags, so that a lost receipt is covered.
- If the exit node could not record every tag of an interval, it MUST number that receipt's `Seq` as the previous `Seq` + 3 and set
  `FirstSeq` = `Seq`. An interval number that no receipt covers therefore means unreported packets.
- The exit node MAY send a receipt more than once; receipts can arrive out of order.
- A receiver MUST drop a receipt with `FirstSeq` > `Seq` or Count > 768.
- The exit node MAY withhold receipts while its SURB stock is low, and SHOULD NOT send them before it has received a `KeepAlive` without `ManualPing`
  (Section 4.6.1).
- RECOMMENDED cadence (not normative): a receipt once 50 tags are pending and 250 ms have passed since the previous one, and at once when 192 tags
  are pending.

### 4.14 Session Resumption

Resumption is OPTIONAL. It lets an entry node reconnect under the pseudonym of a PIX session that the exit node still holds, and continue its PIX
state ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)). Only sessions with `UsePIX` on
the stateless socket (bit 3 set, bits 1 and 2 clear) can be resumed.

Entry node:

- It MUST set `Resumable` (bit 6) in the `StartSession` that opens a session it may resume.
- A resume attempt is a `StartSession` under the session's pseudonym with Additional Data bit 33 set, a new challenge (Section 4.11), and the
  capabilities, PIX parameters word and Additional Data bit 32 of the held session.
- It SHOULD set bit 33 only while it still holds PIX state for the pseudonym.
- It MUST check `SessionResumed` as Section 4.4.1 states.
- If it receives `SessionEstablished` in answer to a resume attempt, or can no longer continue the held state, it MUST treat the attempt as failed and
  SHOULD close the session with `SessionError(session ID, NotResumable)`.
- After `NotResumable`, it SHOULD open a new session under a fresh pseudonym.

Exit node:

- It MAY hold a session after the entry node ended its data plane, for a resume window (RECOMMENDED 60 s). A held session can also still be live.
- It MUST answer a resume attempt with `SessionResumed` or `SessionError`; it MUST NOT open a new session for it.
- It MUST refuse with `NotResumable` unless all of the following hold:
  1. it holds an established session under the pseudonym, with `UsePIX` on the stateless socket;
  2. that session was opened with `Resumable` set;
  3. the attempt's challenge is greater than the challenge that opened the held session's current instance, so that a delayed, abandoned attempt
     cannot take over a newer instance;
  4. the attempt's capabilities, PIX parameters word and Additional Data bit 32 equal the held session's.
- It MAY refuse a takeover with `NotResumable` or `Busy` for local reasons, e.g. no PIX cycle paid yet.
- On a takeover, the held instance ends, the attempt's challenge opens the new instance, and the exit node answers `SessionResumed` (Section 4.4.1).

### 4.15 Repeated and Unanswered Requests

- The entry node MAY repeat an unanswered `StartSession`. A repeat MUST carry the same challenge and content and SHOULD carry fresh SURBs. Repeats
  SHOULD follow the schedule of Section 4.10 and end at the establishment timeout.
- A `StartSession` with the pseudonym and challenge of one the exit node already received is a repeat. The exit node MUST NOT open a second session
  for it:
  - while the original is still being processed, it MAY drop the repeat;
  - once the session is established, it SHOULD answer with the same `SessionEstablished` or `SessionResumed`, up to the limit of Section 4.10.
- The entry node MUST ignore a reply whose challenge it no longer awaits.
- An exit node that holds a session under a pseudonym MUST refuse any other `StartSession` under it: with `NoSlotsAvailable` if bit 33 is clear, and
  with `NotResumable` if it is set and Section 4.14 does not apply.
- The exit node MAY leave a refusal unanswered, e.g. when its node-wide budget for refusal replies is spent.
- A node MUST NOT answer a malformed message, a message of unknown type, or a message that names no session or request it holds; it drops them.
- The entry node MUST treat a missing reply like a refusal: the attempt fails at the establishment timeout.

## 5. Design Considerations

### 5.1 CBOR Encoding

The use of CBOR (Concise Binary Object Representation) [02] for session IDs and session targets provides several advantages:

- **Flexible data types**: Supports various data types without fixed-size constraints, enabling session IDs and targets to be represented as integers,
  strings, byte arrays, or structured data.
- **Compact binary encoding**: More efficient than text-based formats like JSON, reducing packet overhead in the constrained HOPR packet payload.
- **Language-agnostic serialisation**: Standardised format with implementations available in multiple programming languages, facilitating
  interoperability.
- **Support for complex identifiers**: Enables session identifiers to encode additional metadata when needed (e.g., node identifiers, timestamps, or
  routing hints).

### 5.2 Challenge-Response Design

The 64-bit challenge field serves multiple purposes in the session start protocol:

- **Request-response correlation**: Enables the entry node to match `SessionEstablished`, `SessionResumed` or `SessionError` responses to the
  corresponding `StartSession` request, even when multiple requests are pending simultaneously.
- **Protection against replay attacks**: When combined with transport-level security, the unpredictable challenge prevents an attacker from replaying
  a captured `StartSession` message to establish unauthorised sessions.
- **Instance identification**: The challenge names the session instance it opens, for errors (Section 4.5) and for takeover ordering (Section 4.14).
- **Low collision probability**: An unpredictable first challenge per pseudonym makes collisions between concurrent requests negligible.

### 5.3 Capability Negotiation

The single-byte capability field provides a compact mechanism for protocol negotiation:

- **Up to 8 independent flags**: Each bit can represent a distinct capability, allowing peers to negotiate multiple features simultaneously.
- **Future protocol extensions**: As new session features are developed, capability bits can be assigned without changing the message format.
- **Ignored unknown bits**: Receivers ignore capability bits they do not know, so a new capability MUST be safe to ignore; one that a receiver must
  understand needs a new version number (Section 6.1).
- **Minimal overhead**: A single byte adds negligible overhead while providing sufficient flexibility for anticipated protocol evolution.

### 5.4 Transport Independence

The session start protocol is intentionally transport-agnostic, making it suitable for various network environments:

- **Packet-based transport**: Works over any packet-based transport layer that provides bidirectional communication.
- **Designed for HOPR, not limited to it**: While optimised for HOPR packets
  ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)), the protocol can be used over other transports such as raw UDP,
  WebSockets, or QUIC.
- **No ordering assumptions**: The protocol does not require ordered message delivery, making it suitable for unreliable transports.
- **No reliability assumptions**: The protocol does not depend on reliable delivery; implementations can add timeouts and retransmission logic as
  needed for their specific transport.

### 5.5 Error Handling

The protocol provides structured error reporting to enable intelligent failure handling:

- **Specific error codes**: Well-defined error codes (Section 4.5.1) enable entry nodes to distinguish between different failure scenarios and adjust
  their behaviour accordingly.
- **Challenge correlation**: Including the original challenge in error messages ensures that entry nodes can correctly attribute errors to specific
  requests.
- **Graceful resource exhaustion**: The "No Slots Available" error allows exit nodes to signal capacity limits, enabling entry nodes to try
  alternative exit nodes. An exit node may still leave a refusal unanswered (Section 4.15).
- **Temporary vs. permanent failures**: The error code taxonomy distinguishes between temporary failures (Busy) that warrant retry, semi-permanent
  failures (No Slots Available) that suggest trying a different node, and permanent failures (codes `0x03`–`0x05`) that the same request cannot
  overcome.

## 6. Compatibility

### 6.1 Version Compatibility

- This document version (v5.0.0) is not the wire version: the protocol keeps version `0x04` and grows under the additive-extension rule below.
- New message types, error codes, capability bits, `KeepAlive` flags and Additional Data bits MAY be added without a version bump, provided that:
  - receivers drop unknown message types, read unknown error codes as `0x00`, and ignore unknown bits;
  - a sender uses a new feature only after the peer has opted in (e.g. Additional Data bit 32 or 33, or capability `Resumable`).
- A change that receivers must understand MUST use a new version number.
- Implementations MUST reject messages with unknown or unsupported version numbers.
- Version negotiation mechanisms are out of scope for this specification; if needed, they should be addressed in future RFCs.
- Version history:
  - `0x04` extended the `StartSession` Additional Data to 16 bytes. Added since under the additive-extension rule: `ForwardReceipts`,
    `SessionResumed`, error codes `0x05`–`0x06`, capability bit 6, `KeepAlive` flag `0x04` and Additional Data bits 63..0.
  - `0x03` added the `SsaCommit` and `SsaRequest` messages for PIX incentivization and the `SessionError` identifier type. Deposit data and
    retransmission requests in `SsaRequest` were added under `0x03`.
  - `0x02` is the version prior to PIX.

### 6.2 Transport Requirements

- The protocol requires a bidirectional communication channel between entry and exit nodes.
- No assumptions are made about message ordering; messages may arrive out of order.
- No assumptions are made about reliability; implementations should add timeout and retransmission logic as appropriate.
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

The following attack vectors exist when the protocol is used without adequate transport-level security:

- **Replay attacks**: Captured `StartSession` messages can be replayed without additional timestamp or nonce mechanisms. Mitigation requires
  transport-level encryption and authentication.
- **Man-in-the-middle attacks**: The protocol alone does not prevent an active attacker from intercepting and modifying messages. Transport-level
  security is required.
- **Information disclosure**: Session targets may expose service information (e.g., destination addresses) if not encrypted at the transport layer.
- **Resource exhaustion**: Attackers can flood exit nodes with excessive session establishment requests, potentially exhausting available session
  slots. Rate limiting is essential. Refusal replies travel over SURBs the requester chose and can cost the exit node tickets, so an exit node MAY
  leave refusals unanswered (Section 4.15).
- **Session hijacking**: A guessed or leaked pseudonym lets an attacker send control messages for the session. Pseudonyms MUST be random.
- **Session takeover**: A resume attempt is authorised by the pseudonym alone: whoever knows it can take over a session the exit node holds for
  resumption. Additional Data bits 63..34 are reserved for a future resume secret [03].
- **Stale errors**: A `SessionError` identified by session ID cannot name the instance, so a delayed one can close a successor instance under the same
  pseudonym. Errors to a `Resumable` entry node are identified by challenge for this reason.

### 7.3 Mitigation Strategies

Implementations SHOULD employ the following strategies to mitigate security risks:

- **Transport-level security**: Use HOPR packet encryption ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)) or other
  transport-level encryption and authentication mechanisms to protect against replay, man-in-the-middle, and information disclosure attacks.
- **Rate limiting**: Implement rate limiting for incoming session establishment requests to prevent resource exhaustion attacks. Limits can be
  per-peer or global; one budget for refusal replies covers all refusal reasons.
- **Unpredictable session identifiers**: Draw each new session's pseudonym at random to prevent session hijacking and enumeration.
- **Session timeout mechanisms**: Implement session timeouts to automatically clean up stale sessions and free resources. Keep-alive messages can be
  used to maintain active sessions.
- **Challenge expiration**: Optionally expire challenges after a configurable timeout to limit the window for replay attacks.

## 8. Future Work

Potential areas for future protocol enhancements include:

- **Session parameter renegotiation**: Mechanisms to renegotiate session parameters (capabilities, targets) without tearing down and re-establishing
  the session.
- **Performance optimisations**: Techniques to reduce session establishment latency for high-frequency session creation scenarios, such as session
  pooling or 0-RTT establishment.
- **Enhanced capability negotiation**: More sophisticated capability negotiation mechanisms, including capability versioning and feature discovery.
- **Heartbeat and health monitoring**: Enhanced keep-alive mechanisms that can carry health status information or quality-of-service metrics.
- **Resume authentication**: Binding a resume attempt to a secret of the original entry node, in Additional Data bits 63..34 [03].
- **Sealed targets**: Specifying the encryption of `Sealed` session targets (Section 4.3.2).

## 9. Implementation Notes

Informative implementation guidance is in Appendix 2.

## 10. Appendix 1

Within HOPR, the session ID is the entry node's 10-byte packet pseudonym
([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)):

- The entry node uses one pseudonym for all packets of a session, for the session's whole life.
- CBOR encoding: a byte string of length 10, 11 bytes in all (`0x4A` ‖ pseudonym).
- Human-readable form: 20 lowercase hexadecimal digits, e.g. `1f2e3d4c5b6a79880a1b`.
- Start messages use application tag `0x01`, and session data uses tag `0x02` for every session
  ([RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)).
- A receiver assigns session data to a session by the pseudonym of the packet that carries it, not by tag. On the entry node, a packet that arrives
  over a SURB belongs to the pseudonym the SURB was issued under.

## 11. Appendix 2 (informative)

Implementation guidance; not required for interoperability.

- **Pending-request state**: The challenge allows implementations to maintain minimal state for pending session establishment requests, using the
  challenge as a key in a hash table or similar data structure.
- **Testing recommendations**: Implementations should include comprehensive tests covering:
  - **Session target format variations**: Test with various session target formats (IPv4, IPv6, DNS names, service IDs, edge cases) to ensure
    correct CBOR encoding and decoding.
  - **Network failure simulation**: Simulate packet loss, delays, and timeouts to verify correct timeout handling and retransmission logic.
  - **Challenge uniqueness and correlation**: Verify that challenges are generated uniquely and that responses are correctly correlated with requests,
    including handling of duplicate challenges.
  - **Capability negotiation edge cases**: Test capability negotiation with various combinations of set and unset capability bits, including forward
    and backward compatibility scenarios.
  - **CBOR encoding correctness**: Validate that CBOR encoding and decoding of session IDs and targets is correct and handles all expected data types.
  - **Error handling**: Test all error codes and verify that error messages are correctly generated and handled.

## 12. Update Log

- v5.0.0 (2026-12-15): Follows hoprnet master 85566e47e2. The session ID is the entry node's pseudonym. Added `ForwardReceipts`, `SessionResumed` and
  resumption, error codes `0x05`–`0x06`, capability `Resumable`, `KeepAlive` flag `ManualPing`, Additional Data bits 63..0, the session target
  schema, repeat and silent-drop rules, and the additive-extension rule (the wire version stays `0x04`). Unknown capability bits are now ignored.
  Corrected the version history. Moved implementation guidance to Appendix 2.

## 13. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Bormann, C. & Hoffman, P. (2013). [Concise Binary Object Representation (CBOR)](https://datatracker.ietf.org/doc/html/rfc7049). _IETF RFC 7049_.

[03] HOPR. (2026). [Session takeover: bind resumption to a secret of the original Entry (MAC in StartSession)](https://github.com/hoprnet/hoprnet/issues/8723).
_hoprnet issue #8723_.
