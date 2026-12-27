# RFC-0004: HOPR Packet Protocol

- **RFC Number:** 0004
- **Title:** HOPR Packet Protocol
- **Status:** Finalised
- **Author(s):** Lukas Pohanka (@NumberFour8)
- **Created:** 2025-03-19
- **Updated:** 2026-12-24
- **Version:** v3.0.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md), [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md),
  [RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md), [RFC-0007](../RFC-0007-economic-reward-system/0007-economic-reward-system.md),
  [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md), [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md),
  [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)

## 1. Abstract

This RFC describes the wire format of a HOPR packet and its encoding and decoding protocols. The HOPR packet format is heavily based on the Sphinx
packet format [01], as it aims to fulfil a similar set of goals: providing anonymous, indistinguishable packets that hide path length and ensure
unlinkability of messages. The HOPR packet format extends Sphinx by adding information to support incentivisation of individual relay nodes through
the Proof of Relay mechanism.

The Proof of Relay (PoR) mechanism is described in [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md). This RFC focuses on the packet
structure and cryptographic operations required for packet creation, forwarding, and processing.

## 2. Introduction

The HOPR packet format is the fundamental building block of the HOPR protocol, enabling the construction of the HOPR mix network. The format is
designed to create indistinguishable packets sent between source and destination through a set of relay nodes, as defined in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md), thereby achieving unlinkability of messages between sender and destination.

In the HOPR protocol, relay nodes SHOULD perform packet mixing as described in [RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md) to provide
additional protection against timing analysis. The packet format is built on the Sphinx packet format [01] but adds per-hop information to enable
incentivisation of relay nodes (except the last hop) for their relay services. The final hop receives a zero-value ticket (section 3.1). Exit nodes
are paid through PIX ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)), and
[RFC-0007](../RFC-0007-economic-reward-system/0007-economic-reward-system.md) describes the economic reward system.

The HOPR packet format does not require a reliable underlying transport or in-order delivery, making it suitable for deployment over UDP or other
connectionless protocols. Packet payloads are encrypted, and the final hop detects a payload modified in transit (section 5.3.3); payload authenticity
is not guaranteed by this layer and MAY be provided by overlay protocols such as the session protocol
([RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md)). The packet format is optimised to minimise overhead and maximise payload capacity
within the fixed packet size constraint.

The HOPR packet consists of two primary parts:

1. **Meta packet** (also called the **Sphinx packet**): carries the routing information for the selected path and the encrypted payload. The meta
   packet includes:
   - An `Alpha` value (ephemeral public key) for establishing shared secrets
   - A `Header` containing routing information and per-hop instructions
   - An encrypted payload (`EncPayload`) containing the actual message data

   The meta packet structure and processing are described in detail in sections 3 and 5 of this RFC.

2. **Ticket**: contains payment and proof-of-relay information for the next hop on the path. The ticket structure enables probabilistic micropayments
   to incentivise relay nodes. Tickets are described in [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md).

These two parts are concatenated to form the complete HOPR packet, which has a fixed size regardless of the actual payload length to prevent traffic
analysis based on packet size. This fixed size is achieved by padding payloads which fall below the maximum size in bytes.

**This document specifies header version `001` carried on stream protocol `/hopr/mix/1.3.0` (section 2.3); its document version (v3.0.0) is not a wire
version.**

### 2.1. Conventions and terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [02] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series. Additionally, the following packet-protocol-specific terms are defined:

**Peer public/private key** (also **pubkey** or **privkey**): part of a cryptographic key pair owned by a peer. The public key is used to establish
shared secrets for onion encryption, whilst the private key is kept secret and used to decrypt packets destined for that peer.

**Extended path**: a forward or return path that includes the final destination or original sender respectively. For a forward path of `N` hops, the
extended path contains `N` relay nodes plus the destination node (`N+1` nodes total). For a return path, it contains `N` relay nodes plus the original
sender.

**Pseudonym**: 10 random bytes chosen by a packet sender. A sender MAY use one pseudonym for many packets; a Session keeps one for its whole life
([RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)).

**SURB id**: 8 bytes that identify one SURB of a pseudonym (section 3.4.3).

**Final hop**: the last node of an extended path: the destination of a forward packet, or the original sender of a reply. Its `HeaderPrefix` has
`i = 0` (section 3.4.1).

**SenderId**: `Pseudonym || SURB id` (18 bytes). The sender delivers it to the final hop inside the header.

**Node ID** (`ID_i`): the node ID of peer `P_i`: the big-endian `u32` key id that the HOPR chain indexer assigns to each announced account. All nodes
MUST use this assignment.

**|x|**: denotes the binary representation length of `x` in bytes. This notation is used throughout the specification to indicate field sizes.

If character strings (delimited via double-quotes, such as `"xyz-abc-123"`) are used in place of byte strings, their ASCII single-byte encoding is
assumed. Non-ASCII character strings are not used throughout this document. `a || b` denotes concatenation, `x[a..b]` the bytes of `x` from offset `a`
(inclusive) to `b` (exclusive), and `be32(k)` the 4-byte big-endian encoding of `k`.

### 2.2. Global packet format parameters

The HOPR packet format requires certain cryptographic primitives in place, namely:

- an Elliptic Curve (EC) group where the Elliptic Curve Diffie-Hellman Problem (ECDLP) is hard. The peer public keys correspond to points on the
  chosen EC. The peer private keys correspond to scalars of the corresponding finite field.
- Pseudo-Random Permutation (PRP), commonly represented by a symmetric cipher
- Pseudo-Random Generator (PRG), commonly represented by a stream cipher or a block cipher in stream mode
- One-time authenticator `OA(K, M)` where K denotes a one-time key and M is the message being authenticated
- a Key Derivation Function (KDF) allowing:
  - generation of secret key material from a high-entropy pre-key K, context string C, and a salt S: `KDF(C, K, S)`. KDF will perform the necessary
    expansion to match the size required by the output. The Salt `S` argument is optional and MAY be omitted.
  - if the above is applied to an EC point as `K`, the point MUST be in its compressed form.
- Hash to Field (Scalar) operation `HS(S,T)` which computes a field element of the elliptic curve from
  [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md), given the secret `S` and a tag `T`.

The concrete instantiations of these primitives are given in Appendix A. All the primitives MUST have corresponding security bounds (e.g., they all
have 128-bit security) and the generated key material MUST also satisfy the required bounds of the primitives.

`PacketMax` is the size of the padded payload without its `PaddingTag`. Its first `ZeroPrefix` bytes are always zero (section 3.4.4), so a
`PacketPayload` has at most `PacketMax - ZeroPrefix` bytes.

The parameters of this version:

| Parameter                                                                   | Bytes                          |
| --------------------------------------------------------------------------- | ------------------------------ |
| `Alpha` (compressed edwards25519 point)                                     | 32                             |
| `ID` (node ID)                                                              | 4                              |
| `T` (OA tag)                                                                | 16                             |
| `PoRString` ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)) | 53                             |
| `RoutingInfoLen` = 1 + `ID` + `T` + `PoRString`                             | 74                             |
| `Pseudonym`                                                                 | 10                             |
| `SenderId`                                                                  | 18                             |
| `Header` = 1 + `SenderId` + 3 × `RoutingInfoLen`                            | 241                            |
| `Header` and its OA tag                                                     | 257                            |
| `PacketMax`                                                                 | 3247                           |
| `PaddingTag` (value `0xAA`)                                                 | 1                              |
| `ZeroPrefix` (all `0x00`)                                                   | 16                             |
| `PacketPayload`, at most: `PacketMax` - `ZeroPrefix`                        | 3231                           |
| `PaddedPayload` = `PacketMax` + `PaddingTag`                                | 3248                           |
| `Ticket` ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md))    | 132                            |
| `HOPR_Packet`                                                               | 3669 (= 32 + 257 + 3248 + 132) |
| `SenderKey`                                                                 | 16                             |
| `PoRValues` ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)) | 54                             |
| `SURB`                                                                      | 402                            |
| User payload of a packet without SURBs, at most                             | 3230                           |
| SURBs per packet, at most                                                   | 8 (= ⌊3230 / 402⌋)             |
| `ReplayTag`                                                                 | 16                             |

Relays per path (`N`): 0 to 3.

### 2.3. Transport and compatibility

- Packets travel as back-to-back 3669-byte frames, with no other framing, on the libp2p stream protocol `/hopr/mix/1.3.0`.
- Any change of a packet size or layout MUST change this protocol id. The header version bits (section 3.4.1) stay `001`.
- `1.2.0` added the SURB generation byte; `1.3.0` changed the payload size.

## 3. Forward packet creation

The REQUIRED inputs for packet creation are as follows:

- User's packet payload (as a sequence of bytes)
- `SenderId`: the sender's pseudonym followed by a SURB id
- forward path and an OPTIONAL list of one or more return paths (one per SURB)

Paths are lists of peer public keys; the header carries their node IDs (section 2.1).

The `PacketPayload` (section 3.4.2) MUST be at most `PacketMax - ZeroPrefix` (3231) bytes long.

The pseudonym MUST be random. The SURB id of a forward packet MUST be uniformly random.

The size of the forward and return paths (number of relay hops) MUST be between 0 and 3.

### 3.1. Partial ticket creation

The creation of the HOPR packet starts with the creation of the partial ticket structure as defined in
[RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md). If ticket creation fails at this point, the packet creation process MUST be terminated.

The ticket is created almost completely, apart from the Challenge field, which can be populated only after the Proof of Relay values have been fully
created for the packet.

**Zero-value ticket**: a well-formed ticket ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)) whose amount, index, channel epoch and
winning probability are 0; its challenge MAY be random. The ticket sent to a packet's final hop MUST be a zero-value ticket: the sender's when
`N = 0`, otherwise the last relay's.

### 3.2. Generating the Shared secrets

In the next step, shared secrets for individual hops on the forward path are generated, as described in Section 2.2 in [01]:

Assume the length of the path is `N` (between 0 and 3) and each hop's public key is `Phop_i`. The public key of the destination is `Pdst`.

Let the extended path be a list of `Phop_i` and `Pdst` (for `i = 1 .. N`). For `N = 0`, the extended path consists of just `Pdst`.

1. A new random ephemeral key pair is generated, `Epriv` and `Epub` respectively.
2. Set `Alpha` = `Epub` and `Coeff` = `Epriv`
3. For each (i-th) public key `P_i` of the extended path, `i = 1 .. N+1`:
   - `SharedPreSecret_i` = `Coeff` \* `P_i`
   - `SharedSecret_i` = KDF("HASH_KEY_SPHINX_SECRET", `SharedPreSecret_i`, `P_i`)
   - if `i == N+1`, quit the loop
   - `B_i = KDF("HASH_KEY_SPHINX_BLINDING", SharedPreSecret_i, Alpha)`
   - `Alpha = B_i \* Alpha`
   - `Coeff = B_i \* Coeff`
4. Return the `Alpha` of step 2 (`Epub`) and the list of `SharedSecret_i`

For path of length `N`, the list length of the Shared secrets is `N+1`.

If an invalid elliptic curve point is encountered anywhere during step 3, the computation MUST fail with an error. The process then MAY restart from
step 1.

`B_i` is converted to a scalar as in Appendix A. If the conversion fails or yields 0, the computation MUST fail with an error; the process then MAY
restart from step 1.

`Alpha` is encoded as a compressed point (Appendix A).

### 3.3. Generating the Proof of Relay

The packet generation continues with per-hop proof generation of relay values, Ticket challenge, and Acknowledgement challenge for the first
downstream node. This generation is done for each hop on the path.

This is described in [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md) and is a two-step process.

The first step uses the List of shared secrets for the extended path as input. As a result, there is a list of length N, where each entry contains:

- Ticket challenge for the hop i+1 on the extended path
- Hint value for the i-th hop

Both values in each list entry are elliptic curve points. The Ticket challenge value MAY be transformed via a one-way cryptographic hash function,
whose output MAY be truncated. See [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md) on how such representation is instantiated.

This list consists of `PoRStrings_i` entries.

In the second step of the PoR generation, the input is the first Shared secret from the List and optionally the second Shared secret (if the extended
path is longer than 1). It outputs additional two entries:

- Acknowledgement challenge for the first hop
- Ticket challenge for the first ticket

Also, here, both values are EC points, where the latter MAY be represented via the same one-way representation.

This tuple is called `PoRValues` and is used to finalise the partial Ticket: the Ticket challenge fills in the missing part in the `Ticket`.

`PoRString` (53 bytes) and `PoRValues` (54 bytes, starting with the `path_len` byte `N+1`) have the byte layouts given in
[RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md).

### 3.4. Forward meta packet creation

At this point, there is enough information to generate the meta packet, which is a logical construct that does not contain the `ticket` yet.

The meta packet consists of the following components:

- `Alpha` value
- `Header` (an instantiation of the Sphinx mix header)
- padded and encrypted payload `EncPayload`

The above order of these components is canonical and MUST be followed when a packet is serialised to its binary form. The definitions of the above
components follow in the next sections.

The `Alpha` value is obtained from the Shared secrets generation phase.

The `Header` is created differently depending on whether this packet is a forward packet or a reply packet.

The creation of the `EncPayload` depends on whether the packet is routed via the forward path or return path.

#### 3.4.1. Header creation

The header creation also closely follows [01] Section 3.2. Its creation is almost identical whether it is being created for the forward or return
path.

The input for the header creation is:

- Extended path: node IDs `ID_1 .. ID_{N+1}`
- Shared secrets `SharedSecret_1 .. SharedSecret_{N+1}` from section 3.2
- `PoRString_1 .. PoRString_N` (`PoRString_k` is for relay `k`)
- `SenderId`
- `NoAckFlag` and `ReplyFlag`

Let `HeaderPrefix_i` be a single byte, where:

- Bits 7–5 (most significant first) are the version and MUST be `001`.
- Bit 4 is the `NoAckFlag`: 1 when the final hop MUST NOT acknowledge the packet (section 5.4).
- Bit 3 is the `ReplyFlag`: 1 if the header is created for a return path (SURB), otherwise 0.
- Bits 2–0 are `i`, the number of hops after the node that reads the prefix; `i = 0` marks the final hop.
- Bits 4 and 3 MUST be 0 in `HeaderPrefix_i` for `i > 0`; only `HeaderPrefix_0` carries the flags.

For example, `HeaderPrefix_3` and a reply's `HeaderPrefix_0`:

```
HeaderPrefix_3 = 0 0 1 0 0 0 1 1
HeaderPrefix_0 = 0 0 1 0 1 0 0 0
```

The `HeaderPrefix_i` MUST not be computed for `i > 7`.

Let `|T|` denote the output size of the one-time authenticator, `RIL = RoutingInfoLen = 1 + |ID| + |T| + |PoRString|` and
`HeaderLen = 1 + |SenderId| + 3 * RIL` (section 2.2).

Allocate a zeroised `HdrExt` buffer of `HeaderLen + RIL` bytes and another zeroed buffer `OATag` of `|T|` bytes.

For each i = 1 up to N+1, with `k = N - i + 2`, do:

1. Initialise PRG with `SharedSecret_k`
2. If i is equal to 1
   - Set `HdrExt[0]` to `HeaderPrefix_0`
   - Copy `SenderId` to `HdrExt` at offset 1
   - Fill `HdrExt[1 + |SenderId| .. 1 + |SenderId| + (3 - N) * RIL]` with uniformly random bytes
   - XOR PRG bytes `0 .. 1 + |SenderId| + (3 - N) * RIL` into `HdrExt` over the same range
   - If N > 0, copy the `Filler` bytes (below) to `HdrExt[1 + |SenderId| + (3 - N) * RIL .. HeaderLen]`
3. If i is greater than 1:
   - Copy `HdrExt[0 .. HeaderLen]` to `HdrExt[RIL .. RIL + HeaderLen]`
   - Set `HdrExt[0]` to `HeaderPrefix_{i-1}`
   - Copy `ID_{k+1}` (the next node) to `HdrExt` at offset 1
   - Copy `OATag` to `HdrExt` at offset `1 + |ID|`
   - Copy `PoRString_k` to `HdrExt` at offset `1 + |ID| + |T|`
   - XOR PRG bytes `0 .. HeaderLen` into `HdrExt[0 .. HeaderLen]`
4. Compute `K_tag` = KDF("HASH_KEY_TAG", `SharedSecret_k`)
5. Compute `OA(K_tag, HdrExt[0 .. HeaderLen])` and copy its output of `|T|` bytes to `OATag`

`Filler` (`N * RIL` bytes) is computed as follows:

- Allocate a zeroed buffer `Filler` of `N * RIL` bytes
- For each j from 1 to N: XOR the bytes `HeaderLen - (j - 1) * RIL .. HeaderLen + RIL` of a new PRG instance initialised with `SharedSecret_j` into
  `Filler[0 .. j * RIL]`

The output is `HdrExt[0 .. HeaderLen]` and the `OATag`:

```
Header {
  header: [u8; HeaderLen],   // 241
  oa_tag: [u8; |T|]          // 16
}
```

#### 3.4.2. Forward payload creation

The packet payload consists of the User payload given at the beginning of section 3. However, if any non-zero number of return paths has been given as
well, the packet payload MUST consist of that many Single Use Reply Blocks (SURBs) that are prepended to the User payload.

The total size of the packet payload MUST not exceed `PacketMax - ZeroPrefix` bytes, and therefore the size of the User payload and the number of
SURBs are bounded.

A packet MAY only contain SURBs and no User payload. There MUST NOT be more than 15 SURBs in a single packet; at most 8 fit (section 2.2).

For the above reasons, the forward payload MUST consist of:

- the packet signals and the number of SURBs
- all SURBs (if the number was non-zero)
- User's payload

```
PacketPayload {
  signals: u4,
  num_surbs: u4,
  surbs: [Surb; num_surbs]
  user_payload: [u8; <variable length>]
}
```

The `signals` and `num_surbs` fields are encoded as a single byte: the most-significant 4 bits are the `signals`, the least-significant 4 bits the
`num_surbs`.

| `signals` | Name           | Meaning                                                          |
| --------- | -------------- | ---------------------------------------------------------------- |
| `0x0`     | none           |                                                                  |
| `0x1`     | `SurbDistress` | the replier is low on SURBs for this pseudonym                   |
| `0x3`     | `OutOfSurbs`   | the replier used its last SURB for this pseudonym; implies `0x1` |

- Other values are reserved; a receiver MUST reject the packet.
- A sender MUST set `signals` to 0 on packets not sent over a SURB.
- The low-SURB threshold for `SurbDistress` is local.

The user payload usually consists of the Application layer protocol as described in
[RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md), but it can be arbitrary.

#### 3.4.3. Generating SURBs

The Single Use Reply Block is always generated by the sender for its chosen pseudonym. Its purpose is to allow reply packet generation sent on the
return path from the recipient back to the sender.

The process of generating a single SURB is very similar to the process of creating the forward packet header.

As the `SURB` is sent to the packet recipient, it also has its counterpart, called `ReplyOpener`. The `ReplyOpener` is generated alongside the SURB
and is kept by the sender to decrypt the reply packet delivered to it using the associated SURB.

SURB ids: SURB `k` of a packet (`k = 1 .. num_surbs`, in payload order) MUST be created with `SenderId_k`, where:

- `SenderId_1` is the packet's own `SenderId`
- `SenderId_{k+1} = Pseudonym || BLAKE3(be32(k) || SenderId_k)[0..8]`

The recipient derives the same sequence from the packet's `SenderId`; SURBs carry no id on the wire.

Inputs for creating a `SURB` and the `ReplyOpener`:

- return path
- `SenderId_k`
- the SURB generation (section 4.3)

The generation of `SURB` and its corresponding `ReplyOpener` is as follows:

Assume the length of the return path is N (between 0 and 3) and each hop's public key is `Phop_i`. The public key of the sender is `Psrc`.

Let the extended return path be a list of `Phop_i` and `Psrc` (for i = 1 .. N). For N = 0, the Extended return path consists of just `Psrc`.

1. Generate a Shared secret list (`SharedSecret_i`) for the extended return path and the corresponding `Alpha` value as given in section 3.2.
2. Generate PoR for the given extended return path: list of `PoRStrings_i` and `PoRValues`
3. Generate Reply packet `Header` for the extended return path as in section 3.4.1, with `SenderId_k`, `ReplyFlag` = 1 and `NoAckFlag` = 0.
4. Generate `SenderKey`: 16 uniformly random bytes.

`SURB` MUST have this fixed-size layout (402 bytes, no length prefix):

```
SURB {
  first_hop_ident: [u8; 4],   // node ID of the first node of the extended return path (Psrc if N = 0)
  alpha: [u8; 32],            // Alpha of the return path
  header: Header,             // 241 + 16
  sender_key: [u8; 16],       // SenderKey
  por_values: PoRValues,      // 54, RFC-0005; starts with path_len = N + 1
  pix: [u8; 38],              // RFC-0012; all zero when absent
  generation: u8              // section 4.3
}
```

- [RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md) defines the `pix` block.
- A replier MUST ignore the `pix` block of a SURB whose `path_len` is 1.

The corresponding `ReplyOpener` MUST consist of:

- `SenderKey`
- Shared secret list (`SharedSecret_i`)

```
ReplyOpener {
  sender_key: [u8; 16]
  rp_shared_secrets: [SharedSecret; N+1]
}
```

The sender keeps the `ReplyOpener`, finds it by the `SenderId_k` of the reply, and MUST discard it after one successful reply. It puts the `SURB` in
the forward packet payload.

#### 3.4.4. Payload padding

The packet payload MUST be padded in accordance with [01] to exactly `PacketMax + |PaddingTag|` (3248) bytes:

```
PaddedPayload {
  zeros: [0x00; PacketMax - |PacketPayload|],   // at least ZeroPrefix (16) bytes
  padding_tag: 0xAA,
  payload: PacketPayload
}
```

The first `ZeroPrefix` bytes are the zero prefix `0^κ` of [01] (section 3.3). The final hop checks them (section 5.3.3).

#### 3.4.5. Payload encryption

The encryption of the padded payload follows the same procedure from [01]. Start with `EncPayload = PaddedPayload`.

For each i = N+1 down to 1:

1. Generate `Kprp` = KDF("HASH_KEY_PRP", `SharedSecret_i`)
2. Transform `EncPayload` using PRP:

```
EncPayload = PRP(Kprp, EncPayload)
```

The layer of the first hop is thus the outermost. The Meta packet is formed from `Alpha`, `Header`, and `EncPayload`.

### 3.5. Final forward packet overview

The final structure of the HOPR packet format MUST consist of the logical meta packet with the `ticket` attached:

```
HOPR_Packet {
  alpha: Alpha,
  header: Header,
  encrypted_payload: EncPayload,
  ticket: Ticket
}
```

The packet is then sent to the peer represented by the first public key of the forward path.

Note that the size of the packet is exactly `|HOPR_Packet| = |Alpha| + |Header| + PacketMax + |PaddingTag| + |ticket|` (3669 bytes). It can also be
referred to as the size of the logical meta packet plus `|ticket|`.

## 4. Reply packet creation

The recipient of a forward packet stores its SURBs under the packet's pseudonym, each with its `SenderId_k` (section 3.4.3). A reply to that pseudonym
MUST use such a SURB, chosen as in section 4.3.

The following inputs are REQUIRED to create the reply packet:

- User's packet payload (as a sequence of bytes)
- Single Use Reply Block (`SURB`) and its `SenderId_k`

The final reply packet is a `HOPR_Packet` and the means of getting the values needed for its construction are given in the next sections.

### 4.1. Reply packet ticket creation

The `PoRValues` and first reply hop node ID (`first_hop_ident`) are extracted from the used `SURB`.

- `path_len > 1`: the ticket is for the relay `first_hop_ident` ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)).
- `path_len = 1`: the ticket is a zero-value ticket (section 3.1) for the SURB creator.

The Challenge from the `PoRValues` (`por_values`) in the `SURB` is used to construct the complete `Ticket` for the first hop.

### 4.2. Reply meta packet creation

The `Alpha` value (`alpha` field) and the packet `Header` (`header` field) are extracted from the used `SURB`.

#### 4.2.1. Reply payload creation

The reply payload is constructed as `PacketPayload` in section 3.4.2. However, the reply payload MUST not contain any SURBs.

```
PacketPayload {
  signals: u4,
  num_surbs: u4,   // = zero
  surbs: [Surb; 0] // empty
  user_payload: [u8; <variable length>]
}
```

The `PacketPayload` then MUST be padded to get `PaddedPayload` as described in section 3.4.4.

#### 4.2.2. Reply payload encryption

The `SenderKey` (`sender_key` field) is extracted from the used `SURB`.

The `PaddedPayload` of the reply packet MUST be encrypted as follows:

1. Generate `Kprp_reply` = KDF("HASH_KEY_REPLY_PRP", `SenderKey`, `SenderId_k`)
2. Transform the `PaddedPayload` using PRP:

```
EncPayload = PRP(Kprp_reply, PaddedPayload)
```

This finalises all the fields of the `HOPR_Packet` for the reply. The `HOPR_Packet` is sent to the node with node ID `first_hop_ident`.

### 4.3. SURB use and generations

Use order:

- A replier MUST use the SURBs of a pseudonym oldest first, all SURBs that carry a PIX share
  ([RFC-0012](../RFC-0012-protocol-for-incentivization-of-exits/0012-protocol-for-incentivization-of-exits.md)) before any that does not.
- A replier MUST NOT use a SURB whose `path_len` is 0.
- A replier MAY skip SURBs whose first relay it cannot pay ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)).

Generations (`generation`, a `u8`):

- Generation `a` is newer than `b` iff `a != b` and `(a - b) mod 256 < 128`.
- A creator MUST stamp the same generation on every SURB of one packet.
- A creator MUST advance the generation by 1 (mod 256) when the replier is to discard the SURBs it holds for the pseudonym, e.g. after a relay on
  their return paths failed. A return-path change alone does not advance it.

On receiving SURBs for a pseudonym, with `g` the generation of the first SURB, a replier MUST:

1. discard the SURBs whose generation is not `g`;
2. if `g` is newer than the generation it holds for that pseudonym, discard all stored SURBs of that pseudonym, then store the batch;
3. if `g` differs from the held generation and is not newer, discard the batch;
4. if no generation is held or `g` equals it, store the batch.

Lifetimes:

- A creator SHOULD keep the `ReplyOpener`s of a pseudonym until it has sent no SURBs and received no reply for it for 600 s, and each `ReplyOpener`
  for at most 3600 s (RECOMMENDED values).

## 5. Packet processing

This section describes the behaviour of processing a `HOPR_Packet` instance when received by a peer (hop). Let `Phop_priv` be the private key
corresponding to the public key `Phop` of the peer processing the packet.

A received frame MUST be exactly `|HOPR_Packet|` (3669) bytes: `Alpha` (32) || `Header` (257) || `EncPayload` (3248) || `Ticket` (132). As per section
3.5, the order of the fields in `HOPR_Packet` is canonical, therefore the `Ticket` starts exactly at |HOPR_Packet| - |Ticket| byte-offset.

The resulting Meta packet is processed first, and if this processing is successful, the `Ticket` is validated as well (relays only, section 5.4), as
defined in [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md).

If any of the operations fail, the packet MUST be rejected. Section 5.4 says which rejected packets are acknowledged.

### 5.1. Advancing the Alpha value

A node MUST reject the packet if `Alpha` does not decompress to an edwards25519 point of order ℓ (the prime-order subgroup, identity excluded). This
is the check `α ∈ G*` of [01] (section 3.6). For some keys a mixed-order `Alpha` yields the same shared secret as its prime-order component, so a
modified packet would pass this hop and fail at the next.

To recover the `SharedSecret_i`, the `Alpha` value MUST be transformed using the following transformation:

1. Compute `SharedPreKey_i` = `Phop_priv` \* `Alpha`
2. `SharedSecret_i` = KDF("HASH_KEY_SPHINX_SECRET", `SharedPreKey_i`, `Phop`)
3. `B_i` = KDF("HASH_KEY_SPHINX_BLINDING", `SharedPreKey_i`, `Alpha`)
4. `Alpha` = `B_i` \* `Alpha`

`B_i` in step 3 is converted to a scalar as in section 3.2. The node MUST reject the packet if the conversion fails or `B_i` is 0.

Should the process fail in any of these steps (due to invalid EC point or field scalar), the process MUST terminate with an error and the entire
packet MUST be rejected.

Replay protection:

- `ReplayTag` = KDF("HASH_KEY_PACKET_TAG", `SharedSecret_i`) (16 bytes).
- A node MUST reject a packet whose `ReplayTag` it has recorded.
- A node MUST record a `ReplayTag` only after the packet's OA tag verified (section 5.2 step 3).
- The record MAY be bounded and probabilistic: it MAY forget old tags, and MAY reject a fresh packet as a false positive.

### 5.2. Header processing

In the next steps, the `Header` (field `header`) is processed using the derived `SharedSecret_i`.

As per section 3.4.1, the `Header` consists of two byte sequences of fixed length: the `header` and `oa_tag`. Let |T| be the fixed byte-length of
`oa_tag`, |Header| the fixed byte-length of `header` and `RIL` = `RoutingInfoLen`.

1. Generate `K_tag` = KDF("HASH_KEY_TAG", `SharedSecret_i`)
2. Compute `oa_tag_c` = OA(`K_tag`, `header`)
3. If `oa_tag_c` != `oa_tag`, the entire packet MUST be rejected.
4. Initialise PRG with `SharedSecret_i` and XOR PRG bytes `0 .. |Header|` to `header`
5. The first byte of the transformed `header` represents the `HeaderPrefix`:
   - Verify that the first 3 most significant bits represent the supported version (`001`), otherwise the entire packet MUST be rejected.
   - If 3 least significant bits are not all zeros (meaning this node is a relay):
     - Bits 4 and 3 (`NoAckFlag`, `ReplyFlag`) are ignored.
     - `ID` = `header[1 .. 1 + |ID|]`. If `ID` is not the node ID of an announced node, the entire packet MUST be rejected.
     - `Tag_next` = `header[1 + |ID| .. 1 + |ID| + |T|]`
     - `PoRString_i` = `header[1 + |ID| + |T| .. RIL]`
     - Set `header[0 .. |Header| - RIL]` to `header[RIL .. |Header|]`
     - Set `header[|Header| - RIL .. |Header|]` to PRG bytes `|Header| .. |Header| + RIL`
     - The header for the next node is `header || Tag_next`
   - Otherwise, if all 3 least significant bits are all zeroes, it means this node is the recipient:
     - Recover `SenderId` as `header[1 .. 1 + |SenderId|]`
     - Recover the `NoAckFlag` (bit 4) and `ReplyFlag` (bit 3)

### 5.3. Packet processing

In the next step, the `encrypted_payload` is decrypted:

1. Generate `Kprp` = KDF("HASH_KEY_PRP", `SharedSecret_i`)
2. Transform the `encrypted_payload` using the inverse PRP:

```
new_payload = PRP⁻¹(Kprp, encrypted_payload)
```

#### 5.3.1. Forwarded packet

If the processed header indicated that the packet is destined for another node, the `new_payload` is the `encrypted_payload: EncryptedPayload`. The
updated `header` and `alpha` values from the previous steps are used to construct the forwarded packet. A new `ticket` structure is created for the
recipient (as described in [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)), while the current `ticket` structure MUST be verified (as
also described in [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)). If the next node is the final hop (`i = 1` in this relay's
`HeaderPrefix`), the new ticket is a zero-value ticket (section 3.1).

The forwarded packet MUST have the identical structure:

```
HOPR_Packet {
  alpha: Alpha,
  header: Header,
  encrypted_payload: EncPayload,
  ticket: Ticket
}
```

#### 5.3.2. Final packet

If the processed header indicated that this node is the final destination of the packet, the `ReplyFlag` is used to indicate subsequent processing.

The final hop MUST NOT require its ticket to verify and MAY ignore it.

##### 5.3.2.1. Forward packet

If the `ReplyFlag` is set to 0, the packet is a forward (not a reply) packet.

The `new_payload` MUST be the `PaddedPayload`.

##### 5.3.2.2. Reply packet

If the `ReplyFlag` is set to 1, it indicates that this is a reply packet that requires further processing. The `SenderId` extracted during header
processing is used to find the corresponding `ReplyOpener`. If it is not found, the packet MUST be rejected.

Once the `ReplyOpener` is found, the `rp_shared_secrets` (`SharedSecret_1 .. SharedSecret_{N+1}` of the return path) are used to decrypt the
`new_payload`:

For each `k` = N+1 down to 1 do:

1. Generate `Kprp` = KDF("HASH_KEY_PRP", `SharedSecret_k`)
2. Transform the `new_payload` using PRP:

```
new_payload = PRP(Kprp, new_payload)
```

This will invert the PRP⁻¹ transformations done at each hop of the return path. Finally, the additional reply PRP transformation has to be inverted
(using `sender_key` from the `ReplyOpener` and the `SenderId`):

1. Generate `Kprp_reply` = KDF("HASH_KEY_REPLY_PRP", `sender_key`, `SenderId`)
2. Transform the `new_payload` using the inverse PRP:

```
new_payload = PRP⁻¹(Kprp_reply, new_payload)
```

The `new_payload` now MUST be `PaddedPayload`. Once the reply is processed successfully, the node MUST discard the `ReplyOpener`.

#### 5.3.3. Interpreting the payload

In any case, the `new_payload` is `PaddedPayload`. The node MUST reject the packet unless:

- the first `ZeroPrefix` (16) bytes of `new_payload` are `0x00`;
- `new_payload` contains `0xAA`, and the bytes after its first `0xAA` (the `PacketPayload`) are non-empty;
- `signals` is `0x0`, `0x1` or `0x3`;
- `1 + num_surbs * |SURB| <= |PacketPayload|`.

The zero-prefix check is that of [01] (section 3.6): a modified payload decrypts to random bytes and passes it with probability `2^-128`. Relays
cannot check it.

If `num_surbs` > 0 and the packet is not an acknowledgement packet (section 5.4.1), the contained SURBs SHOULD be stored for future reply packet
creation under the pseudonym of the `SenderId`, with SURB ids per section 3.4.3 and the rules of section 4.3.

If `NoAckFlag` = 1, the `user_payload` is an acknowledgement batch (section 5.4.1). Otherwise the `user_payload` can then be used by the upper
protocol layer.

### 5.4. Ticket verification and acknowledgement

A relay MUST pre-verify the `ticket` using the `SharedSecret_i` and validate it, as defined in
[RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md). The final hop does not (section 5.3.2).

A node acknowledges to the previous hop as follows:

| Packet                                                                            | Acknowledgement                                                                                    |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| relay, processed successfully                                                     | MUST, once handed to the next hop                                                                  |
| final, `NoAckFlag` = 0, passed sections 5.1–5.3                                   | MUST                                                                                               |
| final, `NoAckFlag` = 1                                                            | MUST NOT                                                                                           |
| failed sections 5.1–5.3 (Sphinx decoding), ticket parsing or PoR pre-verification | MUST NOT                                                                                           |
| replay (section 5.1)                                                              | MUST NOT                                                                                           |
| relay, passed the above, then failed ticket validation or later processing        | MUST send a random acknowledgement ([RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md)) |

The acknowledgement is the structure of [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md) (96 bytes), made with the half-key
`HS(SharedSecret_i, "HASH_KEY_ACK_KEY")`. `HS(SharedSecret_i, "HASH_KEY_ACK_KEY")` is the scalar in the field of the elliptic curve chosen in
[RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md).

#### 5.4.1. Acknowledgement packet

Acknowledgements travel in an acknowledgement packet, sent directly to the previous hop:

- a forward packet with `N = 0` and a zero-value ticket;
- `NoAckFlag` = 1, a random `SenderId`, `signals` = 0;
- `user_payload` = `n` (u16, big-endian) || `Acknowledgement_1` || ... || `Acknowledgement_n`, with `n <= 33`.

An acknowledgement packet SHOULD NOT carry a SURB. A node MAY put several acknowledgements for the same previous hop into one acknowledgement packet.
A receiver MUST treat every final packet with `NoAckFlag` = 1 as an acknowledgement packet, and MUST reject it if `user_payload` is shorter than
`2 + 96 * n` bytes.

## 6. Appendix A

The current version is instantiated using the following cryptographic primitives:

- **Group**: edwards25519 [07], subgroup of prime order ℓ. Points (`Alpha`, public keys, KDF inputs) are encoded as 32-byte compressed points [07].
- **Peer keys**: Ed25519 key pairs [07]. The private scalar is `clamp(SHA-512(seed)[0..32]) mod ℓ`.
- **clamp(b)** for 32 bytes `b`: `b[0] &= 0xF8`, `b[31] &= 0x7F`, `b[31] |= 0x40`, read little-endian.
- **Scalar from KDF output** (`B_i`): `clamp(b) mod ℓ` of the 32 output bytes.
- **KDF** is instantiated using Blake3 in KDF mode [06], where the optional salt `S` is prepended to the key material `K`:
  `KDF(C,K,S) = blake3_kdf(C, S || K)`. If `S` is omitted: `KDF(C,K) = blake3_kdf(C,K)`. The output is read from the extendable output to the length
  needed. `K` MUST be at least 16 bytes.
- **PRG** is instantiated using ChaCha20 [03] (32-byte key, 12-byte nonce, block counter starting at 0). PRG byte `p` is byte `p` of the key stream.
- **OA** is instantiated with Poly1305 [03]: `OA(K, M) = Poly1305(K, M || 0x00^z)`, where `z` is the smallest number of zero bytes making `|M| + z` a
  multiple of 16 (15 for the 241-byte `header`). Poly1305 over `M` alone gives a different tag.
- **PRP** is instantiated using the Lioness wide-block cipher [05] over ChaCha20 and Blake3, on the 3248-byte `PaddedPayload`:
  - key `k1 || k2 || k3 || k4` (32 bytes each), IV `iv1 || iv2` (12 bytes each);
  - `L` = the first 32 bytes, `R` = the rest;
  - `PRP`: `R ^= ChaCha20(L ^ k1, iv1)`; `L ^= H(k2, R)`; `R ^= ChaCha20(L ^ k3, iv2)`; `L ^= H(k4, R)`;
  - `PRP⁻¹`: the same four steps in reverse order;
  - `ChaCha20(key, nonce)` is the key stream from counter 0; `H(k, x)` is Blake3 in keyed-hash mode [06] with a 32-byte output.
- **HS** is instantiated via `hash_to_field` [04] to the secp256k1 scalar field, with `expand_message_xmd` over SHA3-256, `L` = 48 and
  `DST = "secp256k1_XMD:SHA3-256_SSWU_RO_" || T`. `S` is the secret input.
- **BLAKE3** in the SURB id derivation (section 3.4.3) is the plain Blake3 hash [06].

KDF uses and output splits:

| Output           | Context `C`                | `K`                                           | `S`                     | Bytes | Split                           |
| ---------------- | -------------------------- | --------------------------------------------- | ----------------------- | ----- | ------------------------------- |
| `SharedSecret_i` | `HASH_KEY_SPHINX_SECRET`   | `SharedPreSecret_i` (`SharedPreKey_i` in 5.1) | `P_i`                   | 32    |                                 |
| `B_i`            | `HASH_KEY_SPHINX_BLINDING` | `SharedPreSecret_i`                           | `Alpha` before blinding | 32    | scalar as above                 |
| PRG key          | `HASH_KEY_PRG`             | `SharedSecret_i`                              |                         | 44    | nonce `[0..12]`, key `[12..44]` |
| `K_tag`          | `HASH_KEY_TAG`             | `SharedSecret_i`                              |                         | 32    | Poly1305 one-time key           |
| `ReplayTag`      | `HASH_KEY_PACKET_TAG`      | `SharedSecret_i`                              |                         | 16    |                                 |
| `Kprp`           | `HASH_KEY_PRP`             | `SharedSecret_i`                              |                         | 152   | IV `[0..24]`, key `[24..152]`   |
| `Kprp_reply`     | `HASH_KEY_REPLY_PRP`       | `SenderKey`                                   | `SenderId`              | 152   | as `Kprp`                       |

## 7. Update Log

- v3.0.0 (2026-12-24): The padded payload starts with a 16-byte zero prefix (`ZeroPrefix`), which the final hop checks: the payload integrity check of
  [01]. A `PacketPayload` is at most 3231 bytes, a user payload without SURBs at most 3230. Packet sizes and layout are unchanged; the stream protocol
  stays `/hopr/mix/1.3.0`.
- v2.0.0 (2026-12-24): The document now follows hoprnet master `85566e47e2`. Header final-hop data is the 18-byte `SenderId` with derived SURB ids;
  fixed-size 402-byte SURB with PIX block and generation byte; SURB use order and generation rules; packet signal values; acknowledgement packet with
  batched acknowledgements and which failures are acknowledged; zero-value final-hop ticket; flags only in the final hop's header prefix; prime-order
  alpha check; replay-tag recording rule; parameters table, node IDs and the `/hopr/mix/1.3.0` stream protocol; corrected header, filler and PRP
  indices; exact cryptographic instantiation in Appendix A.
- v1.0.1 (2026-06-19): Corrected spelling to use British English.

## 8. References

[01] Danezis, G., & Goldberg, I. (2009). [Sphinx: A Compact and Provably Secure Mix Format](https://cypherpunks.ca/~iang/pubs/Sphinx_Oakland09.pdf).
_2009 30th IEEE Symposium on Security and Privacy_, 262-277.

[02] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[03] Nir, Y., & Langley, A. (2015). [ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc7539.html). _IETF RFC 7539_.

[04] Faz-Hernandez, A., et al. (2023). [Hashing to Elliptic Curves](https://www.rfc-editor.org/rfc/rfc9380.html). _IETF RFC 9380_.

[05] Anderson, R., & Biham, E. (1996). Two practical and provably secure block ciphers: BEAR and LION. _In International Workshop on Fast Software
Encryption (pp. 113-120). Berlin, Heidelberg: Springer Berlin Heidelberg._

[06] Connor, J., Aumasson, J.-P., Neves, S., & Wilcox-O’Hearn, Z. (2021).
[BLAKE 3 one function, fast everywhere](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf)

[07] Josefsson, S., & Liusvaara, I. (2017). [Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032.html). _IETF
RFC 8032_.
