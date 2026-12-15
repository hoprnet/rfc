# RFC-0008: Session Data Protocol

- **RFC Number:** 0008
- **Title:** Session Data Protocol
- **Status:** Finalised
- **Author(s):** Tino Breddin (@tolbrino), Lukas Pohanka (@NumberFour8)
- **Created:** 2025-08-15
- **Updated:** 2026-12-15
- **Version:** v2.0.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md),
  [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)

## 1. Abstract

This RFC specifies the HOPR session data protocol, which provides reliable and unreliable data transmission capabilities over the HOPR mixnet. The
protocol implements TCP-like features [01] including message segmentation, reassembly, acknowledgement, and retransmission, whilst maintaining
simplicity and efficiency suitable for mixnet deployment. This protocol works in conjunction with the HOPR session start protocol
([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)) to provide complete session management capabilities for applications
within the HOPR ecosystem.

The protocol supports both reliable (TCP-like) and unreliable (UDP-like) transmission modes, allowing applications to choose the appropriate trade-off
between reliability and latency for their use case.

## 2. Motivation

The HOPR mixnet uses HOPR packets ([RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)) to transport data between nodes. This
fundamental packet-sending mechanism operates as a fire-and-forget transport similar to UDP [02], providing no guarantees of delivery, ordering, or
message boundaries. Whilst this simplicity is appropriate for the packet layer, application developers typically require higher-level features such
as:

- **Reliable delivery**: ensuring that messages are delivered or that the sender is notified of failures
- **Message ordering**: receiving messages in the order they were sent
- **Message segmentation**: handling messages larger than the fixed packet size
- **Flow control**: managing transmission rates to prevent overwhelming receivers

To ease adoption, HOPR nodes must provide a way for applications to use these features without reimplementing TCP [01] or UDP [02] from scratch. Since
the HOPR protocol is not IP-based, implementing these protocols directly would require complex IP protocol emulation.

The HOPR session data protocol fills this gap by providing both reliable and unreliable data transmission modes directly over the HOPR packet
transport. Session establishment and lifecycle management are handled by the HOPR session start protocol
([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)), whilst this protocol focuses exclusively on efficient data
transmission once a session is established.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [03] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series. Additionally, this document defines the following session-protocol-specific terms:

- **stream**: the sequence of frames that one endpoint of a Session sends to the other. A Session has two independent streams, one per direction.

- **frame**: a logical unit of data transmission in the session protocol, of at most 63 segments, identified by its frame ID. Frame boundaries are
  not application message boundaries, except in an unreliable Session with NoDelay, where each frame carries exactly one application datagram
  (§4.6.1).

- **segment**: a fragment of a frame. Frames larger than the segment size are split into segments for transmission, with each segment carrying
  metadata about its position within the frame to enable reassembly.

- **frame ID**: a 32-bit unsigned integer that identifies a frame within a stream. Frame ID values are interpreted as big-endian unsigned integers.
  The first frame ID of a stream is 1, or the stream base (§4.3.5); each further frame increments it by exactly 1.

- **sequence number (SeqNum)**: an 8-bit unsigned integer indicating a segment's position within its frame (0-indexed, 0 to 62). This enables correct
  reassembly of frames from segments.

- **sequence flags (SeqFlags)**: an 8-bit value encoding the termination flag and the number of segments in the frame.

- **MTU (maximum transmission unit)**: the maximum size of the session data carried by a single HOPR packet, denoted as `C` throughout this
  specification. `C` is the application data size of [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md): 3238 bytes with the
  packet format of [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md).

- **terminating segment**: a special segment with the termination flag set that signals the end of the sender's stream. Terminating segments carry no
  data payload.

## 4. Specification

### 4.1 Protocol Overview

The HOPR session data protocol operates at version 1 and consists of three message types that work together to provide reliable or unreliable data
transmission:

1. **segment messages**: Carry actual data fragments
2. **retransmission request messages**: Request missing segments
3. **frame acknowledgement messages**: Confirm successful frame receipt

The protocol supports two operational modes (§4.6), selected by the Session's capability bits
([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)):

- **Unreliable Mode**: Fast, stateless operation similar to UDP [02]
- **Reliable Mode**: Stateful operation with acknowledgements and retransmissions, in three variants: ACK, NACK, and ACK + NACK

Session establishment and lifecycle management are handled by the HOPR Session Start Protocol. All multi-byte integer fields use network byte order
(big-endian) encoding to ensure consistent interpretation across different architectures.

### 4.2 Session Data Protocol Message Format

All Session Data Protocol messages follow a common structure:

```mermaid
packet
title "Common Structure"
+8: "Version"
+8: "Type"
+16: "Length"
+32: "Payload (variable-length)"
+32: "..."
```

| Field       | Size     | Description               | Value                                                                       |
| ----------- | -------- | ------------------------- | --------------------------------------------------------------------------- |
| **Version** | 1 byte   | Protocol version          | MUST be `0x01` for version 1                                                |
| **Type**    | 1 byte   | Message type discriminant | See Message Types table below                                               |
| **Length**  | 2 bytes  | Payload length in bytes   | Maximum is `C - 4`; exactly `C - 4` for Request and Acknowledgement; receive tolerance in §4.2.4 |
| **Payload** | Variable | Message-specific data     | Format depends on message type                                              |

#### 4.2.1 Message Types

| Type Code | Name                   | Description                       |
| --------- | ---------------------- | --------------------------------- |
| `0x00`    | Segment                | Carries actual data fragments     |
| `0x01`    | Retransmission Request | Requests missing segments         |
| `0x02`    | Frame Acknowledgement  | Confirms successful frame receipt |

#### 4.2.2 Byte Order

All multi-byte integer fields and values in the Session Data Protocol MUST be encoded and interpreted in network byte order (big-endian). This applies
to:

**Protocol Message Fields:**

- **Length** field (2 bytes) in the common message format
- **Frame ID** field (4 bytes) in Segment, Retransmission Request, and Frame Acknowledgement messages
- Any future numeric fields added to the protocol

This requirement ensures consistent interpretation across different architectures and prevents interoperability issues between implementations.

#### 4.2.3 Carriage over Packets

- Messages travel as [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md) application data with the Session tag `0x02`; the
  receiver assigns them to a Session by the packet's pseudonym, the Session ID of
  [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md).
- A packet's application data MUST contain only messages, back to back, with no bytes between or after them.
- Senders SHOULD NOT split a message across two packets.
- The receiver concatenates the application data of a Session's packets, in arrival order, into one byte stream and reads messages from it by their
  Length.
- A split message is read whole only when its parts arrive consecutively; after a lost or reordered part, the following bytes are misframed and
  usually end the stream (table below).

| Condition                                                    | Receiver action                                                                  |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| Version is not `0x01`                                        | MUST stop reading the incoming stream; the next message boundary is unknown      |
| Length above `C - 4` (plus the tolerance of §4.2.4)          | MUST stop reading the incoming stream; the next message boundary is unknown      |
| Unknown Type                                                 | MUST skip the message (Length bytes) and continue                                |
| Payload that does not parse (§4.3.2, §4.4.3, §4.5.2)         | MUST skip the message (Length bytes) and continue                                |

#### 4.2.4 Payload Size Tolerance (Transitional)

While the change of the packet payload size (hoprnet#8819) is rolled out, the `C` of two peers may differ by up to 16 bytes:

- Receivers MUST accept a Length up to their own `C - 4` plus 16 bytes.
- Receivers MUST accept a Request or Acknowledgement payload whose length differs from their own `C - 4` by at most 16 bytes, and MUST ignore trailing
  bytes that do not form a whole entry.

### 4.3 Segment Message

#### 4.3.1 Segment Structure

```mermaid
packet
title "Segment"
+32: "Frame ID"
+8: "Sequence Number"
+8: "Sequence Flags"
+48: "Segment Data (variable-length)"
+32: "..."
```

| Field               | Size     | Description                             | Valid Range                    |
| ------------------- | -------- | --------------------------------------- | ------------------------------ |
| **Frame ID**        | 4 bytes  | Frame identifier                        | 1 to 4,294,967,295             |
| **Sequence Number** | 1 byte   | Segment position within frame (0-based) | 0 to Segment Count - 1 (≤ 62)  |
| **Sequence Flags**  | 1 byte   | Segment metadata flags                  | See Sequence Flags table below |
| **Segment Data**    | Variable | Payload data                            | 0 to (`C - 10`) bytes          |

#### 4.3.2 Sequence Flags Bitmap

| Bit | Flag Name            | Description                   | Values                                                    |
| --- | -------------------- | ----------------------------- | --------------------------------------------------------- |
| 7   | **Termination Flag** | Indicates terminating segment | `0` = Normal, `1` = Terminating                           |
| 6   | **Reserved**         | Reserved for future use       | MUST be sent as `0`; receivers MUST ignore it             |
| 5-0 | **Segment Count**    | Total segments in frame       | `1`-`63`; `0` is invalid                                  |

A receiver MUST discard a segment:

- with Frame ID 0, or a Sequence Number not below its Segment Count;
- whose Segment Count differs from that of the segments of the same frame it already holds;
- that duplicates a segment it already holds.

A frame is terminating if any of its segments has the Termination Flag set.

#### 4.3.3 Segmentation Rules

| Rule                       | Requirement | Description                                                                        |
| -------------------------- | ----------- | ---------------------------------------------------------------------------------- |
| **Segmentation Threshold** | MUST        | Frames MUST be segmented when larger than `(C - 10)` bytes                         |
| **Maximum Segments**       | MUST        | Maximum 63 segments per frame (6-bit Segment Count); 8 in reliable modes (§4.6.2)  |
| **Segment Sizing**         | SHOULD      | Each segment except the last SHOULD be of equal size                               |
| **Empty Segments**         | MUST        | Empty segments MUST be valid (used for terminating segments)                       |
| **Frame ID Ordering**      | MUST        | Each new frame of a stream MUST have the previous frame ID plus 1 (§4.3.5)         |

#### 4.3.4 Protocol Constants

| Constant                       | Value         | Description                                                 |
| ------------------------------ | ------------- | ----------------------------------------------------------- |
| **Protocol Version**           | `0x01`        | Current protocol version                                    |
| **Segment Overhead**           | 10 bytes      | Header overhead per segment (4 common + 6 segment)          |
| **Maximum Frame ID**           | 4,294,967,295 | Maximum 32-bit frame identifier                             |
| **Maximum Segments**           | 63            | Maximum segments per frame; 8 in reliable modes             |
| **Maximum Payload Length**     | `C - 4` bytes | Maximum message payload size                                |
| **Control Payload Length**     | `C - 4` bytes | Exact Request and Acknowledgement payload size              |
| **Payload Size Tolerance**     | 16 bytes      | Transitional receive tolerance (§4.2.4)                     |
| **Maximum Stream Base**        | 2^31          | Highest first frame ID of a resumed Session's streams       |

#### 4.3.5 Frame IDs

- The first frame ID of a stream is 1.
- For a Session resumed through the `SessionResumed` message of
  [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md) (unreliable Sessions only), both streams start at the agreed
  `stream_base` (1 to 2^31).
- Senders MUST give each new frame the previous frame ID plus 1; retransmitted segments keep their frame ID.
- Receivers MUST drop segments whose frame ID is below the first frame ID of the stream.
- Frame ID 0 is invalid. A stream ends after frame ID 4,294,967,295; senders MUST NOT wrap around to 0.
- Receivers deliver frames in frame-ID order and MUST NOT deliver a frame twice.

### 4.4 Retransmission Request Message

#### 4.4.1 Request Structure

```mermaid
packet
title "Retransmission Request Message"
+32: "Frame ID 1"
+8: "Missing Bitmap 1"
+32: "Frame ID 2"
+8: "Missing Bitmap 2"
+32: "Frame ID 3"
+8: "Missing Bitmap 3"
+40: "..."
```

The message contains a sequence of 5-byte entries:

| Field              | Size    | Description                | Format                         |
| ------------------ | ------- | -------------------------- | ------------------------------ |
| **Frame ID**       | 4 bytes | Frame identifier           | 1 to 4,294,967,295; `0` = padding |
| **Missing Bitmap** | 1 byte  | Bitmap of missing segments | See Missing Bitmap table below |

#### 4.4.2 Missing Bitmap Format

Segment `i` maps to bit `7 - i` (most significant bit first); bits are numbered as in §4.3.2.

| Bit | Mask   | Sequence Number | Description                   |
| --- | ------ | --------------- | ----------------------------- |
| 7   | `0x80` | Segment 0       | `1` = Missing, `0` = Received |
| 6   | `0x40` | Segment 1       | `1` = Missing, `0` = Received |
| 5   | `0x20` | Segment 2       | `1` = Missing, `0` = Received |
| 4   | `0x10` | Segment 3       | `1` = Missing, `0` = Received |
| 3   | `0x08` | Segment 4       | `1` = Missing, `0` = Received |
| 2   | `0x04` | Segment 5       | `1` = Missing, `0` = Received |
| 1   | `0x02` | Segment 6       | `1` = Missing, `0` = Received |
| 0   | `0x01` | Segment 7       | `1` = Missing, `0` = Received |

**Note:** This message covers only segments 0 to 7 of a frame (1-byte bitmap), so reliable modes limit frames to 8 segments. Unreliable mode sends no
requests and allows up to 63 segments per frame.

#### 4.4.3 Request Rules

| Rule              | Requirement | Description                                                              |
| ----------------- | ----------- | ------------------------------------------------------------------------ |
| **Ordering**      | MUST        | Entries MUST be ordered by Frame ID (ascending)                          |
| **Padding**       | MUST        | The payload MUST be exactly `C - 4` bytes, zero-filled after the entries |
| **Padding Entry** | MUST        | Receivers MUST ignore entries with Frame ID `0`                          |
| **Entry Limit**   | MUST        | Maximum entries per message: `(C - 4) / 5`                               |
| **Segment Limit** | MUST        | Only the first 8 segments per frame can be requested                     |

A payload whose length does not match (§4.2.4) does not parse.

### 4.5 Frame Acknowledgement Message

#### 4.5.1 Acknowledgement Structure

```mermaid
packet
title "Frame Acknowledgement Message"
+32: "Frame ID 1"
+32: "Frame ID 2"
+32: "Frame ID 3"
+32: "..."
```

| Field             | Size         | Description                              | Rules                                 |
| ----------------- | ------------ | ---------------------------------------- | ------------------------------------- |
| **Frame ID List** | 4 bytes each | List of fully received frame identifiers | See Acknowledgement Rules table below |

#### 4.5.2 Acknowledgement Rules

| Rule              | Requirement | Description                                                                |
| ----------------- | ----------- | -------------------------------------------------------------------------- |
| **Ordering**      | MUST        | Frame IDs MUST be in ascending order                                       |
| **Padding**       | MUST        | The payload MUST be exactly `C - 4` bytes, zero-filled after the frame IDs |
| **Padding Entry** | MUST        | Receivers MUST ignore Frame ID `0`                                         |
| **Entry Limit**   | MUST        | Maximum frame IDs per message: `(C - 4) / 4`                               |
| **Completeness**  | MUST        | Only acknowledge frames that are fully received                            |

A payload whose length does not match (§4.2.4) does not parse.

### 4.6 Transmission Modes

The mode follows the Session's capability bits ([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)); both endpoints use
the same mode.

| Capability bits                       | Mode                   |
| ------------------------------------- | ---------------------- |
| Segmentation not set                  | This protocol is not used; application bytes go into packets unchanged |
| Segmentation, no Retransmission bit   | Unreliable             |
| RetransmissionAck only                | Reliable, ACK          |
| RetransmissionNack only               | Reliable, NACK         |
| RetransmissionAck, RetransmissionNack | Reliable, ACK + NACK   |

#### 4.6.1 Unreliable Mode

- Endpoints send only Segment messages and ignore Requests and Acknowledgements.
- No delivery guarantees; frames are delivered in frame-ID order, and a frame still missing after the frame timeout (§4.7) is skipped.
- With NoDelay, a sender puts each application datagram into exactly one frame, and the receiver delivers each frame as one datagram.
- Suitable for real-time or loss-tolerant applications.

#### 4.6.2 Reliable Modes

| Rule                    | Modes          | Requirement                                                                                                      |
| ----------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Frame size**          | all            | Frames MUST NOT exceed 8 segments                                                                                |
| **Acknowledgement**     | all            | The receiver MUST acknowledge each frame once all its segments have arrived                                      |
| **Re-acknowledgement**  | all            | The receiver SHOULD acknowledge a duplicate of a frame it already delivered, in case the first acknowledgement was lost |
| **Request**             | NACK, ACK+NACK | The receiver SHOULD request the missing segments of an incomplete frame after the request delay (§4.7)           |
| **Serving requests**    | all            | The sender SHOULD retransmit the requested segments it still holds, within the bounds of §7.2                   |
| **Full retransmission** | ACK, ACK+NACK  | The sender SHOULD retransmit all segments of a frame that is neither acknowledged nor served on request within the retransmission delay (§4.7) |
| **Handover**            | ACK+NACK       | The sender SHOULD stop the full retransmission of a frame once it has served a request for it                    |

**Note:** NACK alone cannot recover a frame none of whose segments arrived, since the receiver never learns of it; with single-segment frames this
is every lost frame.

### 4.7 Timers

| Timer                        | Applies to                  | Rule                                                                                                                                  | RECOMMENDED value                                                    |
| ---------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Frame Timeout**            | Receiver, all modes         | SHOULD discard an incomplete frame when no further segment of it has arrived for this long; SHOULD NOT wait longer than this for a missing frame | 3 s                                                                  |
| **Request Delay**            | Receiver, NACK, ACK+NACK    | SHOULD send one request for an incomplete frame when no further segment of it has arrived for this long                              | 200 ms                                                               |
| **Retransmission Delay**     | Sender, ACK, ACK+NACK       | SHOULD retransmit a frame that is neither acknowledged nor served on request after this delay                                        | 200 ms × (Segment Count + 1) after its last segment was sent; 200 ms between further retransmissions |
| **Retransmission Count**     | Sender, ACK, ACK+NACK       | SHOULD NOT retransmit a whole frame more than this many times                                                                         | 2                                                                    |
| **Acknowledgement Batching** | Receiver, all reliable modes | SHOULD send an acknowledgement at most this long after the frame completed, batching frames completed meanwhile                      | 50 ms                                                                |

### 4.8 Session Termination

1. Either party MAY end its stream by sending a terminating segment: a single-segment frame with the next frame ID, no data and Sequence Flags `0x81`.
2. Senders MUST NOT send data frames after a terminating segment.
3. In a reliable mode, the sender SHOULD drain pending acknowledgements for a bounded time before sending the terminating segment.
4. The receiver delivers the terminating frame in frame-ID order, in both modes, and then stops reading the stream.

### 4.9 Example Message Exchanges

All numeric values in the examples below are shown in their logical representation. Frame IDs and other multi-byte integers are encoded in big-endian
format on the wire.

#### 4.9.1 Simple Frame Transmission (Unreliable Mode)

Sending a 300-byte frame with MTU=256 (246 bytes available per segment after 10-byte overhead):

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Segment(frame_id=1, seq_num=0, seq_flags=0b00000010, data[246])
    S->>R: Segment(frame_id=1, seq_num=1, seq_flags=0b00000010, data[54])
```

#### 4.9.2 Frame with Retransmission (Reliable Mode, NACK)

Reliable transmission where the middle segment is lost and retransmitted:

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Segment(frame_id=1, seq_num=0, seq_flags=0b00000011, data[246])
    S-xR: Segment(frame_id=1, seq_num=1, seq_flags=0b00000011, data[246]) - LOST
    S->>R: Segment(frame_id=1, seq_num=2, seq_flags=0b00000011, data[100])

    R->>S: RetransmissionRequest(frame_id=1, missing_bitmap=0b01000000)
    S->>R: Segment(frame_id=1, seq_num=1, seq_flags=0b00000011, data[246]) - RETRANSMITTED
    R->>S: FrameAcknowledgement(frame_ids=[1])
```

#### 4.9.3 Multiple Frame Acknowledgement (Reliable Mode)

Efficiently acknowledging multiple received frames in a batch:

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Segment(frame_id=10, seq_num=0, seq_flags=0b00000001, data[200])
    S->>R: Segment(frame_id=11, seq_num=0, seq_flags=0b00000001, data[150])
    S->>R: Segment(frame_id=12, seq_num=0, seq_flags=0b00000001, data[100])

    R->>S: FrameAcknowledgement(frame_ids=[10, 11, 12])
```

#### 4.9.4 Session Termination (Reliable Mode)

Graceful session termination with acknowledgement:

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Segment(frame_id=5, seq_num=0, seq_flags=0b00000001, data[100])
    R->>S: FrameAcknowledgement(frame_ids=[5])
    S->>R: Segment(frame_id=6, seq_num=0, seq_flags=0b10000001, data[])
    R->>S: FrameAcknowledgement(frame_ids=[6])
```

#### 4.9.5 Session Termination (Unreliable Mode)

Immediate session termination without acknowledgement:

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Segment(frame_id=7, seq_num=0, seq_flags=0b10000001, data[])
```

## 5. Design Considerations

### 5.1 Maximum Segments Limitation

The protocol limits frames to 63 segments due to the 6-bit Segment Count field (0 is invalid). This provides a good balance among:

- Frame size flexibility (up to 63 × (`C - 10`) bytes)
- Protocol overhead (1 byte for sequence information)
- Implementation complexity (simple bitmap for retransmissions, which limits reliable modes to 8 segments)

### 5.2 Frame ID Space

The 32-bit Frame ID space allows for over 4 billion frames per stream. Frame IDs MUST increase by exactly 1 per frame to enable:

- Duplicate detection
- Out-of-order delivery handling
- Simple state management

Frame ID 0 is invalid; a stream ends after frame ID 4,294,967,295 (§4.3.5).

### 5.3 Retransmission Request Design

Limiting retransmission requests to the first 8 segments per frame:

- Keeps message format simple (1-byte bitmap)
- Covers the common case (most frames have ≤8 segments)
- Frames requiring >8 segments can use smaller frame sizes

### 5.4 Protocol Overhead (informative)

- Minimum overhead per segment: 10 bytes (4 header + 6 segment header)
- Maximum protocol efficiency: (C - 10) / C, ~99.7% for C = 3238
- Senders MAY use smaller segments; the reference implementation caps segment data at 1452 bytes, so a segment fills 1462 of the 3238 bytes of a
  packet's application data

## 6. Compatibility

### 6.1 Version Compatibility

- Version 1 is the initial Session Data protocol version
- Document version v2.0.0 is not a wire version: the Version byte stays `0x01` and the wire format did not change, since the v2.0.0 corrections
  (Segment Count, bitmap bit order, padding) describe what implementations already send
- Future versions MUST use different version numbers
- Implementations MUST reject messages with unknown versions by ending the incoming stream (§4.2.3)
- Version negotiation is out of scope for this specification

### 6.2 Transport Requirements

- Requires bidirectional communication channel
- No assumptions about ordering or reliability of packets, as long as each packet carries whole messages (§4.2.3)

## 7. Security Considerations

### 7.1 Protocol Security

- The protocol provides NO encryption or authentication
- Security MUST be provided by the underlying transport
- Frame IDs are predictable and MUST NOT be used for security

### 7.2 Retransmission Amplification

- Requests are unauthenticated, and each served request spends the sender's packets, tickets and SURBs.
- Senders SHOULD bound the retransmissions they serve on request, per frame and per Session.
- Requesters MUST tolerate requests that are not served.

## 8. Future Work

- Enhanced acknowledgement schemes for better efficiency
- Forward error correction for high-loss environments

## 9. Implementation Notes

### 9.1 Testing Recommendations (informative)

- Test with various MTU sizes (256, 512, 1024, 1500, 9000)
- Simulate packet loss, reordering, and duplication
- Verify termination handling under all conditions
- Stress test with maximum frame sizes and counts

## 10. Appendix A: Socket State Machines (informative)

The state machines of a reference socket, in terms of its API events (`write_frame`, `read_frame`).

### 10.1 Unreliable Socket State Machine

```mermaid
stateDiagram-v2
    [*] --> Active: new
    Active --> Active: write_frame
    Active --> Active: read_frame
    Active --> Terminated: receive_terminating
    Active --> Terminated: send_terminating
    Terminated --> [*]
```

### 10.2 Reliable Socket State Machine

```mermaid
stateDiagram-v2
    [*] --> Active: new
    Active --> Active: write_frame
    Active --> Active: read_frame
    Active --> Active: send_ack
    Active --> Active: receive_ack
    Active --> Active: send_request
    Active --> Active: receive_request
    Active --> Active: retransmit
    Active --> Closing: close
    Active --> Closing: receive_terminating
    Closing --> Terminated: acks drained or drain time elapsed
    Terminated --> [*]
```

## 11. Update Log

- v2.0.0 (2026-12-15): Follows hoprnet master 85566e47e2; wire version unchanged. Segment Count holds the number of segments (1-63, terminating
  segment `0x81`); bitmap bit 7 is segment 0; Request and Acknowledgement payloads exactly `C - 4` with a transitional 16-byte tolerance; carriage
  over packets and input handling; frame IDs and stream base; ACK, NACK and ACK + NACK reliable modes, limited to 8 segments; timers replace the
  parameter table (acknowledgement window removed); close drains acknowledgements; re-acknowledgement of duplicates; retransmission amplification;
  socket state machines moved to Appendix A; RFC-0011 added to Related Links.

## 12. References

[01] Postel, J. (1981). [Transmission Control Protocol](https://datatracker.ietf.org/doc/html/rfc793). _IETF RFC 793_.

[02] Postel, J. (1980). [User Datagram Protocol](https://datatracker.ietf.org/doc/html/rfc768). _IETF RFC 768_.

[03] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.
