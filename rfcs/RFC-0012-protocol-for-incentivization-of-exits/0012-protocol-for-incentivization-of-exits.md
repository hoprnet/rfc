# RFC-0012: Protocol for Incentivization of eXits

- **RFC Number:** 0012
- **Title:** Protocol for Incentivization of eXits
- **Status:** Draft
- **Author(s):** Lukas Pohanka (@NumberFour8), Qianchen Yu (@QYuQianchen)
- **Created:** 2025-03-28
- **Updated:** 2026-12-15
- **Version:** v0.7.0 (Draft)
- **Supersedes:** none
- **Related Links:** [RFC-0003](../RFC-0003-hopr-overview/0003-hopr-overview.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md), [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md),
  [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md), [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0011](../RFC-0011-application-protocol/0011-application-protocol.md)

# 1 Abstract

This RFC describes the Protocol for Incentivization of eXits (PIX). It integrates within the ecosystem of HOPR protocol (RFC-0004) and additional
protocols built on top of it (RFC-0008, RFC-0009 and RFC-0011).

This document uses notation and terms established in RFC-0001 and RFC-0002. It is assumed that the protocol is executed within a network of HOPR
mixnet nodes (see RFC-0003).

## 1.1 Motivation

The HOPR protocol as defined in RFC-0004 and the Proof of Relay as defined in RFC-0005 allow incentivization of individual mixnet nodes. The recipient
of the mixnet traffic (sometimes called the Exit node), however, does not receive any incentives at all. This might be a limiting factor in situations
when the sender of the mixnet traffic (sometimes called the Entry node) asks for certain actions to be performed by the Exit node on the Entry's
behalf. In that case, the Exit node does not receive any in-protocol incentives for this particular action.

This is the primary motivation of this RFC, to build an additional sub-protocol that allows incentivization of the Exit node, and is, to some degree
conditional.

## 1.2 Notation

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series. Additionally, the following packet-protocol-specific terms are defined:

- **`||`** denotes byte-string concatenation.

- **`i=0..k`** denotes an index `i` taking all values from `0` to `k-1` (inclusive).

- **`|x|`** denotes the size of the `x` object in bytes.

- Multi-byte numeric values (such as `u16`, `u32` and `u64`) are always encoded as bytes with most-significant byte first (Big Endian).

- If character strings (delimited via double-quotes, such as `"xyz-abc-123"`) are used in place of byte strings, their ASCII single-byte encoding is
  assumed. Non-ASCII character strings are not used throughout this document.

- _CSPRNG_ stands for Cryptographically Secure Pseudorandom Number Generator.

- **SSA** stands for _Session Stealth Address_ - a commitment value derived from polynomial coefficient commitments and an Exit commitment, used as
  the address for allocating PIX incentives.

- **PoK** stands for _Proof of Knowledge_ - a non-interactive zero-knowledge proof that the prover knows the discrete logarithm of a published group
  element.

- **Full-matrix mode** and **constant-term mode** denote the two ways an instantiation MAY commit to the polynomials (Section 2.3.3). Full-matrix
  mode commits to every coefficient (a Feldman commitment), so each share can be verified on its own. Constant-term mode commits only to the
  constant terms, and validity is checked once a polynomial has been interpolated.

- A **batch** is the set of SSAs requested by one `ExitCommitmentRequest` (Section 2.3.8).

- The **front SSA** of a pseudonym is its lowest-indexed SSA that is not yet recovered.

- **Fill** denotes packets the Exit generates itself and sends to the Entry over SURBs, to use up a funded quota (Section 2.3.7).

## 1.3 Goals

The PIX is a protocol between Entry (sender of mixnet traffic) and Exit (the recipient of mixnet traffic) that takes place within a certain time
period when these two entities have some logical communication bound between each other.

The PIX protocol aims to fulfil the following goals:

1. Establishes means to deliver incentives from Entry to Exit
2. During the execution of the Protocol and claiming of incentives, the Exit node MUST NOT learn anything new about the Entry node (the Protocol
   itself discloses no additional information about the Entry)
3. The Exit node MUST be able to claim the incentives only at a point when it has delivered certain amount of traffic (via Return Path in HOPR
   packets, as per RFC-0003) back to the Entry. The amount of traffic SHOULD BE agreed within the protocol upfront. Every Exit-to-Entry packet sent
   over a share-carrying SURB counts as delivered traffic, including fill (Section 2.3.7).
4. The Entry node MUST NOT be able to retract the incentives once it has committed them for the given Exit and agreed traffic amount.
5. The amount of delivered traffic MAY NOT be the only condition to allow the incentive claim by the Exit, but the Entry MUST NOT have any influence
   on setting the outcome of that additional condition.

# 2 Protocol

## 2.1 Setup

Let `C` be an algebraic curve over a finite field `F`, with (sub)group of large order, such that the Diffie-Hellman problem in that (sub)group is
difficult (and MUST BE equivalent to at least 128-bit security). Most commonly, `C` could be an elliptic curve or an Edwards curve with large
prime-order (sub)group.

Let `P[x, t]` denote a polynomial of degree `t` over the finite field `F`, with variable `x`.

Let `H` be a cryptographic hash function, with a fixed size.

The `E(iv, k, m)` and `D(iv, k, m)` operations denote encryption and decryption of a message `m` using a symmetric cipher with secret key `k` and IV
`iv`.

The Protocol for Incentivization of eXits (PIX) is strictly defined between 3 entities: Entry node `A` (also called Client), Exit node `B` (also
called Server) and certain "privacy pool" `W` and governs their interaction to fulfil the goals from Section 1.3. We assume the Entry and Exit nodes
to be HOPR nodes as defined in RFC-0002.

Path rules:

- The return path from `B` to `A` MUST have at least one intermediate hop: on a 0-hop return path no relayer discloses `ack_secret` (RFC-0005), so no
  share can be decrypted. The forward path is unrestricted.
- `A` MUST NOT offer PIX with a 0-hop return path.
- `B` MUST refuse a PIX offer whose return path has 0 hops (`UnacceptablePixParams`, Section 2.3.11).
- `B` MUST ignore a share carried by a 0-hop SURB (RFC-0004).

The specific selection of `C`, `F`, `H` , `E`, `D` and a choice of a privacy pool `W` define a concrete instantiation of PIX.

Let `PoK(x, X, d)` denote a non-interactive proof of knowledge of the discrete logarithm `x` of a group element `X = x * BP`, bound to auxiliary data
`d`, and let `PoKVerify(PoK, X, d)` denote its verification. The concrete construction used by this RFC is given in Section 2.3.3.1.

The points on `C` (group elements) can be represented in a certain encoded form (`EncodedPoint`) that SHOULD BE efficient for over-the-wire transfers
(typically in a compressed form). Assume that `BP` is the base point of large order on `C` (large order (sub)group generator).

A Key Derivation Function `KDF(c, k, s)` allows generation of secret key material from a high-entropy pre-key `k`, context string `c`, and a salt `s`:
`KDF(c, k, s)`. KDF will perform the necessary expansion to match the size required by the output. The Salt `s` argument is optional and MAY be
omitted.

Let the Hash to Field (Scalar) operation `HS(m, d, t)` which computes a field element of `F` from a message `m`, additional binding data `d` that is
hashed alongside `m`, and a domain-separation tag `t`. The `d` argument MAY be empty.

## 2.2 Privacy Pool operations

The Privacy Pool `W` is abstracted out from this RFC as a black-box offering these operations:

| Operation                                             | Caller | Effect                                                                                                 |
| ----------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------ |
| `Deposit(Amount) -> Deposit_Handle`                   | `A`    | Puts funds into `W`, ahead of any Session.                                                             |
| `DepositData(P, i) -> Data_i`                         | `B`    | Produces opaque, pool-specific data for one SSA. `B` sends it to `A` with the `ExitCommitmentRequest`. |
| `Allocate(Amount, Deposit_Handle, Address, Data_i)`   | `A`    | Moves `Amount` of a deposit to `Address`, using `Data_i`.                                              |
| `NotifyDeposit(Address, MinAmount)`                   | `B`    | Completes once the allocations to `Address` add up to at least `MinAmount`.                            |
| `Withdraw(Address, PkPoP_Address, WithdrawalAddress)` | `B`    | Moves the allocations of `Address` to `WithdrawalAddress`, given a proof of possession of its key.     |

`Deposit_Handle` is an abstraction; it can be realised, e.g., via zero-knowledge proving.

To satisfy the goals of PIX in Section 1.3, `W` MUST ensure the anonymity of the depositor and allocator towards the withdrawer. The use of a
`Deposit_Handle` MUST NOT be linkable to the Entry node.

The price of a quota (Section 2.3.7) is not carried by this protocol:

- `A` and `B` MUST agree on it before `A` allocates, e.g. via a published price.
- `A` MUST allocate at least the price to each `SSA_i`.
- `B` treats `SSA_i` as funded once `NotifyDeposit(SSA_i, price)` completes.

## 2.3 Protocol flow

The protocol starts by the Entry node `A` making a deposit via `Deposit` call to `W`, depositing a certain amount of incentives. It keeps its
`Deposit_Handle`. This is typically done ahead of time, before `A` even knows about an Exit `B`.

Once `A` chooses `B` as its Exit, `A` MAY start a Session with `B` (RFC-0009). The binding uses `A`'s return path pseudonym `P` (RFC-0004), which
stays fixed for the Session. All PIX state of both parties is kept per `P` (Section 2.3.10). `A` proposes the PIX parameters at Session start
(Appendix 2).

The protocol follows to perform the first `SSA_Agreement_1` between `A` and `B`:

### 2.3.1 The `SSA_Agreement_i`:

1. The `B` sends the `ExitCommitmentRequest_i`.
2. If `A` never receives `ExitCommitmentRequest_i` from `B`, it MUST not carry on with the next steps.
3. Upon receiving `ExitCommitmentRequest_i` (see Section 2.3.2), `A` MUST check it:
   - a) `ExitCommitment_i` MUST decode to a point of the large order (sub)group of `C` and MUST NOT be the identity element;
   - b) `params` MUST equal the value `A` proposed at Session start (Section 2.3.7);
   - c) the request MUST pass the admission rule of Section 2.3.8.

   If a) or b) fails, `A` MUST terminate the Session (cancelling the binding with common `P`). If c) fails, `A` MUST drop the request without reply.
   Otherwise `A` MUST respond with `EntryCommitment_i`.
4. `A` computes its own half of the SSA as `EntryCommitment_i = M_i_0_0 + M_i_0_1 + ... + M_i_0_(m-1)`, i.e. the sum of the commitments to the
   constant terms of all `m` polynomials, and the corresponding `PoK_i` (see Section 2.3.3.1). `A` knows the discrete logarithm of
   `EntryCommitment_i`, namely `SSA_Priv_i - b_i`.
5. `A` constructs the `EntryCommitment_i` message and sends it to `B`.
6. `A` creates `SSA_i = EntryCommitment_i + ExitCommitment_i` and performs `Allocate(Price, Deposit_Handle, SSA_i, Data_i)` with `W`. `A` MUST NOT
   allocate before the whole `EntryCommitment_i` message has been sent, so that `B` can derive `SSA_i` when the funds appear.
7. `B` MUST terminate the Session if `EntryCommitment_i` is not complete by the commitment deadline (Section 2.3.12).
8. On receiving `EntryCommitment_i`, `B` MUST, in this order:
   - a) check that every polynomial index is below `m` (in constant-term mode the degree is not observable and is taken from `params`);
   - b) check that every coefficient commitment decodes to a point of the large order (sub)group of `C` and is not the identity element;
   - c) once all `m` constant terms are in, compute `EntryCommitment_i = M_i_0_0 + M_i_0_1 + ... + M_i_0_(m-1)` and verify
     `PoKVerify(PoK_i, EntryCommitment_i, P || i)`; if it fails or no `PoK_i` was received, `B` MUST NOT derive a deposit address for `SSA_i` and
     MUST terminate the Session;
   - d) create `SSA_i = EntryCommitment_i + ExitCommitment_i`;
   - e) store `A`'s pseudonym `P` and the coefficient commitments `M_i`;
   - f) await the allocation to `SSA_i` (`NotifyDeposit`).

   On a failure of a) or b), `B` SHOULD terminate the Session; if it does not, it MUST discard the offending message, so that step 7 applies.

`B` MAY withhold service until the allocation in step 8f is observed, or serve a bounded amount before it (Section 2.3.12). `B` MUST terminate the
Session if the allocation is not observed by the deposit deadline (Section 2.3.12).

The communication between `A` (with pseudonym `P`) and `B` continues as specified in the HOPR protocol (RFC-0004), with these additional rules:

- While `A` has shares left, it MUST attach one `EncryptedShare_i_u` to each SURB it sends to `B` under `P` (Section 2.3.4), `t+1+surplus` shares
  for each `u = 0..m`.
- `A` MUST emit all `m*(t+1+surplus)` shares of `SSA_i` before any share of a later SSA. `B` MAY terminate the Session if `A` does not (Appendix 2).
- When `B` sends a packet to `A`, it MUST use a SURB of `P` that carries an `EncryptedShare_i_u` if it holds one, and SHOULD use such SURBs oldest
  first.
- Once the first relayer of the return path acknowledges the packet, `B` decrypts `EncryptedShare_i_u` into `Share_i_u` (Section 2.3.5).
- `B` MUST validate every `Share_i_u` as in Sections 2.3.5 and 2.3.6.
- Once `B` holds `t+1` distinct shares for some `i` and `u` (verified ones, in full-matrix mode), it MAY turn them into `SSA_Priv_i_u` (Section
  2.3.6). Shares are distinct when their `x` values differ; a repeated `x` MUST be discarded.
- Once `SSA_Priv_i_u` is recovered for each `u = 0..m`, `B` computes `SSA_Priv_i = b_i + SSA_Priv_i_0 + SSA_Priv_i_1 + ... + SSA_Priv_i_(m-1)`.
- `B` MAY compute `PkPoP_SSA_i` from `SSA_Priv_i` and perform `Withdraw(SSA_i, PkPoP_SSA_i, WithdrawalAddress)` with `W`.
- `B` SHOULD request `SSA_(i+1)` before `SSA_i` is recovered, under the rules of Section 2.3.8, so that the commitment exchange overlaps the tail of
  the current agreement.
- `B` MUST NOT use `i = 2^32-1`. When no index is left, `B` MUST terminate the Session; `A` has to start over under a new pseudonym.
- `A` MUST make a new `Deposit` once its earlier deposits are allocated.

The following sections give details how are the individual steps from the `SSA_Agreement_i` achieved.

### 2.3.2 Generation of `ExitCommitmentRequest_i` at the Exit

The Exit node generates the `ExitCommitmentRequest` as follows:

It chooses a random scalar `b_i` (via a CSPRNG) and computes `ExitCommitment_i = b_i * BP` where `BP` is the point of large order on curve `C`, and
stores `b_i` associated with the pseudonym `P` and `i`. It obtains `Data_i = DepositData(P, i)` from `W`.

Index rules:

- `i` is an unsigned 32-bit integer and MUST be non-zero; 0 is the "no share attached" marker (Section 2.3.5).
- `B` assigns `i`. A request for new SSAs MUST use indices strictly greater than every index `B` has requested under `P` before.
- `B` SHOULD assign consecutive indices starting at 1; a gap raises the service `A` demands before admitting a successor (Section 2.3.8).
- A repeated request (Section 2.3.8) and a retransmission request (Section 2.3.9) reuse earlier indices.

The number of polynomials `m`, the shares per polynomial `t+1` and the surplus shares per polynomial `surplus` (Section 2.3.4) are proposed by the
Entry at Session start (Appendix 2). The Exit either accepts them or refuses the Session (Section 2.3.7). The Exit MUST echo the accepted values
unchanged in every `ExitCommitmentRequest`, and the Entry MUST terminate the Session if they differ from what it proposed. An implementation MAY impose
tighter bounds than the field widths below (see Appendix 1).

The values are packed into a 32-bit unsigned integer `params`:

| Bits   | Value                                                        |
| ------ | ------------------------------------------------------------ |
| 31..30 | Identifier of the instantiation's curve `C` (see Appendix 1) |
| 29..16 | `m`, with `m >= 1`                                           |
| 15..8  | `t+1`, with `t >= 1`                                         |
| 7..0   | `surplus`                                                    |

A receiver MUST reject `params` with an out-of-range value or a curve identifier other than its own.

One request carries a batch of one or more SSAs (Section 2.3.8). The message SHOULD BE constructed as follows:

```
struct ExitCommitmentRequest {
	P: Pseudonym,
	params: u32,
	entries: [{                          // one per SSA of the batch, ascending i
		i: u32,
		ExitCommitment_i: EncodedPoint,
		Data_i: [u8]                     // opaque pool data, Section 2.2
	}]
}
```

`A` processes each entry as an `ExitCommitmentRequest_i`, all or nothing: it checks every entry (Section 2.3.1 step 3) before it commits to any.

### 2.3.3 Generation of `EntryCommitment_i` at the Entry

The Entry node creates this message once it learns `i` and the `params` value from the `ExitCommitmentRequest` message, and has checked them (Section
2.3.1 step 3).

The Entry generates `m` polynomials, each of degree `t` with (`t+1`) random coefficients (using a CSPRNG) from `F`:
`T_i_0_0, T_i_0_1, ... T_i_0_t, T_i_1_0, T_i_1_1, ... T_i_(m-1)_t` (`T_i_j_k` marks k-th coefficient of the j-th polynomial `T` for i-th SSA
agreement), The entire j-th polynomial of i-th SSA agreement is then `T_i_j[x] = T_i_j_0 + T_i_j_1 * x + ... + T_i_j_t * x^t`. Entry node stores these
polynomials also indexed by pseudonym `P`

The Entry then computes the commitments of each coefficient in every polynomial as: `M_i_r_s = T_i_s_r * BP` (for each `r = 0..t+1, s = 0..m`) - note
the index transposition. Naturally, these commitments form an `t+1`-by-`m` matrix (rows indexed by `r`, columns by `s`) denoted `M_i`.

In other words, each `r`-th row contains every `r`-th coefficient of all `m` polynomials.

**Commitment mode.** Only the first row `M_i_0` (the constant terms) is REQUIRED. The rows `r = 1..t+1` are OPTIONAL, and an instantiation MUST fix
one of two modes:

| Mode          | Rows sent | Share validity                                                     | A faulty share                                                             |
| ------------- | --------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| Full-matrix   | all `t+1` | each share on arrival (Section 2.3.5, step 6)                      | rejected alone and replaced by a surplus share                             |
| Constant-term | `r = 0`   | per polynomial, after interpolation, by opening `M_i_0_u` (2.3.6) | detected only after `t+1` shares of its polynomial; cannot be singled out |

- Constant-term mode cuts the commitment transfer, storage and ingest by a factor of `t+1` and removes per-share group arithmetic.
- Both modes satisfy the goals of Section 1.3: the incentive is protected by `PoK_i` (Section 2.3.3.1) and the interpolation, not by the
  per-coefficient commitments.
- Constant-term mode is RECOMMENDED where the Exit is the sole reconstructing party, as in this protocol: it holds every share and consumes only the
  constant term.
- Full-matrix mode SHOULD be preferred where a share can be corrupted without the Entry being at fault.
- The message format is identical in both modes. An Exit in constant-term mode MUST ignore any `EntryCommitment_i_r` with `r != 0`, SHOULD do so
  without decoding its commitments, and MUST NOT treat it as an error at any point in the exchange.

```
struct EntryCommitment_i {
	P: Pseudonym,
	i: u32,
	PoK_i: ProofOfKnowledge,
	M_i: Matrix (t+1)-by-m, or 1-by-m in constant-term mode
}
```

The message does not fit in one HOPR packet in general, so the implementation SHOULD split it into messages that each carry a slice of a single row:

```
struct EntryCommitment_i_r {
	P: Pseudonym
	i: u32,
	r: u16,
	PoK_i: Option<ProofOfKnowledge>,
	M_i_r: slice of the r-th row in Matrix M_i
}
```

Each message carries the polynomial index with every commitment, so the receiver does not depend on the arrival order.

The messages MUST be emitted in two phases, the second of which is empty in constant-term mode:

1. **Constant terms first.** Every message of row `r = 0` is sent before any other row, so the Exit can derive `SSA_i` as early as possible.
   - `PoK_i` MUST be present on every message of this phase and absent from every message of the second phase; `r = 0` implies its presence.
   - `A` MUST attach the same `PoK_i` to every such message, so no single lost message strands the agreement.
   - The Exit keeps the first `PoK_i` it receives and ignores the rest.
2. **Remaining coefficients, blocked by polynomial** (full-matrix mode only). For a block of polynomial indices, every remaining coefficient of that
   block is sent before the next block, so polynomials become verifiable progressively. The block size SHOULD equal the number of commitments that
   fit in one message.

In constant-term mode the message that completes row `r = 0` yields `EntryCommitment_i`, `SSA_i` and every polynomial's commitment at once. Shares
received before it MUST be retained.

The implementers MAY choose to deny such `t` and `m` choices, where a single `EntryCommitment_i_r` message could carry no commitment at all.

#### 2.3.3.1 Proof of knowledge of the Entry commitment

`PoK_i` proves that the Entry knows the discrete logarithm of `EntryCommitment_i`.

Let `s = T_i_0_0 + T_i_1_0 + ... + T_i_(m-1)_0` be the sum of the constant terms of all `m` polynomials, so that `EntryCommitment_i = s * BP`. The
Entry computes `PoK_i = PoK(s, EntryCommitment_i, P || i)` as a non-interactive Schnorr proof:

1. Choose a nonce `r` uniformly at random from `F` using a CSPRNG and compute `R = r * BP`.
2. Compute the challenge `c = HS(P || i || EntryCommitment_i || R, "", "HASH_SSA_COMMITMENT_PROOF")`, where `i` is encoded as a 32-bit big-endian
   integer and the group elements in their encoded form.
3. Compute `z = r + c * s` over `F`.

```
struct ProofOfKnowledge {
	R: EncodedPoint,
	z: [u8; |z|]
}
```

The nonce `r` MUST be freshly generated for every proof and MUST NOT be derived from `P`, `i`, `EntryCommitment_i` or any other value that can repeat:
two proofs sharing an `r` under different challenges disclose `s` as `(z_1 - z_2) / (c_1 - c_2)`.

The Exit verifies `PoKVerify(PoK_i, EntryCommitment_i, P || i)` by decoding `R`, rejecting it if it does not belong to the large order (sub)group of
`C`, recomputing `c` and checking that

```
z * BP == R + c * EntryCommitment_i
```

A malformed proof and a proof that fails this equation MUST be treated identically.

Why the proof is needed:

- `ExitCommitment_i` is published first, so without `PoK_i` an Entry could pick its constant-term commitments such that it alone knows the discrete
  logarithm of `SSA_i`, and withdraw its own allocation.
- `EntryCommitment_i` and `SSA_i` differ by `b_i`, so the Entry cannot know both discrete logarithms; proving knowledge of the sum suffices.
- The Exit needs no matching proof, since it commits first and cannot adapt `ExitCommitment_i`.

### 2.3.4 Generation of `EncryptedShare_i_u` at the Entry

Once the Entry `A` has generated the polynomials of `SSA_i`, it attaches shares `EncryptedShare_i_u`, `u = 0..m`, to the SURBs it sends to `B`, in the
order of Section 2.3.1.

`EncryptedShare_i_u` therefore denotes a share of the `u`-th polynomial belonging to the `i`-th SSA agreement bound to pseudonym `P`. Note `u` MUST be
an unsigned 16-bit number.

Share rules:

- Shares are not numbered on the wire: a share is identified by its `x` value, derived from the SURB it travels with.
- `A` emits `t+1+surplus` shares for each `u` and `i`. The `surplus` shares absorb lost shares and are part of the quota (Section 2.3.7).
- In full-matrix mode the surplus also absorbs shares that fail verification; in constant-term mode it does not, since a corrupt share is detected
  only after interpolation.

To generate `EncryptedShare_i_u` for some `i > 0`, `0 <= u < m` and pseudonym `P`, the Entry `A` first computes `Share_i_u` as follows:

1. `A` chooses `x = HS(SenderKey, P || i || u, "HASH_SSA_POLY_SHARE_SCALAR")` where `SenderKey` is taken from the SURB the resulting
   `EncryptedShare_i_u` will be associated with - see RFC-0004, `i` is encoded as a 32-bit big-endian integer and `u` as a 16-bit big-endian integer.
   The same `SenderKey` thus yields a different `x` for another agreement or polynomial. If `x = 0`, the share MUST NOT be generated, as it would
   disclose the polynomial's constant term.
2. It evaluates polynomial `T_i_u` associated with pseudonym `P` at `x` over `F`: `y = T_i_u[x] = T_i_u_0 + T_i_u_1 * x + ... + T_i_u_t * x^t`
3. It constructs `Share_i_u` as:

```
Share_i_u {
	i: u32
	u: u16,
	y: [u8; |y|]
}
```

Note, that `|x| = |y|` since they both belong to the same finite field `F`.

The `KDF` is used to derive `(iv, k) = KDF("HASH_SSA_POLY_SHARE", ack_secret, P || i || u)` in order (first `iv` then `k`), where `ack_secret` is the
half-key that the first relayer of the return path from `B` to `A` discloses in its acknowledgement (RFC-0005).

Subsequently, the value `y` is encrypted as `E_y = E(iv, k , y)`.

4. The `EncryptedShare_i_u` is constructed as:

```
EncryptedShare_i_u {
	i: u32
	u: u16,
	E_y: [u8; |E_y|]
}
```

The `EncryptedShare_i_u` is attached as additional recipient data (after `PoRValues` in the SURB, RFC-0004) to the corresponding SURB, with
individual members encoded in the given order. Every SURB carries such a slot; a SURB without a share carries it zeroed, so its `i` is 0. Only `E_y`
is encrypted; `i` and `u` travel in the clear, as the Exit needs them before it holds `ack_secret`.

### 2.3.5 `EncryptedShare_i` decryption and verification

The share slot of every SURB is interpreted as `EncryptedShare_i_u`. If `i` is 0, or the SURB's return path has 0 hops, the SURB MUST be used as if it
carried no share. Otherwise the Exit treats it as a possible `EncryptedShare_i_u`.

The `x` value depends only on the SURB's `SenderKey` and the indices carried in the clear, so `B` MAY compute it as soon as the SURB is received. The
plaintext `y`, however, additionally requires `ack_secret`.

As soon as the `B` uses the associated SURB to send reply data to `A`, the first down stream relayer on the return path sends an `Acknowledgement` (as
per RFC-0005) to `B`, disclosing `ack_secret`.

`B` then uses KDF to generate `iv,k` (as per Section 2.3.4).

Subsequently, it can obtain `Share_i_u = D(iv, k, E_y)`.

In the next step, `B` MUST check:

| Check | Rule                                                                                                 | On failure                                    |
| ----- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 1     | `i` names an SSA `B` requested under `P` and has not retired                                         | ignore the share                              |
| 2     | `EntryCommitment_i` is complete and accepted (Section 2.3.1, step 8)                                 | retain the share until it is, then check it   |
| 3     | `0 <= u < m`                                                                                         | terminate the Session                         |
| 4     | `x` is not zero                                                                                      | terminate the Session                         |
| 5     | `y` is the canonical encoding of an element of `F`; `y = 0` is valid                                 | terminate the Session                         |
| 6     | no share with the same `x` was accepted for this `i` and `u`                                         | discard the share                             |
| 7     | **Full-matrix mode only:** `RHS - LHS = 0` (0 being the neutral element of `C`'s group), see below    | discard the share; see below                  |

Checks 3 to 5 apply to every share, including one that arrives after its polynomial was recovered.

```
LHS = M_i_0_u + x * M_i_1_u + x^2 * M_i_2_u + ... x^t * M_i_t_u
RHS = y * BP
```

Check 7 needs the whole `u`-th column of `M_i`. Shares of a polynomial whose column is not yet complete MUST be retained and checked once it completes
(see Section 2.3.3). A share that fails check 7 MUST NOT occupy a slot of its polynomial, so a later valid share can take its place. `B` MAY tolerate
an implementation-chosen number of such failures and MUST terminate the Session beyond it.

In constant-term mode check 7 is not performed, and checks 1 to 6 are the whole per-share processing. Checks 4 and 6 are then needed for the
interpolation itself: a zero `x` evaluates the polynomial at its constant term, and a repeated `x` makes the interpolation singular. A share that
passes them is retained; whether it belongs to the committed polynomial is settled by Section 2.3.6.

### 2.3.6 Recovery of `SSA_Priv_i_u` and `SSA_Priv_i` at the Exit

Once the Exit `B` determines at least `t+1` distinct `(x, y)`-pairs for a given `i`, `u`, as per previous section, it can recover `SSA_Priv_i_u` by
executing Lagrange interpolation of the `T_i_u[x]` polynomial using those pairs as inputs.

The interpolation will yield the constant term `T_i_u_0` which is equal to `SSA_Priv_i_u`.

`B` MUST then check that the recovered value opens the polynomial's constant-term commitment:

```
SSA_Priv_i_u * BP == M_i_0_u
```

In constant-term mode this is the only validity check of the shares, and it is exact for the value the Exit consumes. In full-matrix mode it is
implied by check 7 of Section 2.3.5, and MAY therefore be skipped.

If the check fails, or the interpolation fails, at least one of the `t+1` shares did not come from the committed polynomial, and `SSA_Priv_i` can
never be completed. `B` MUST terminate the Session at once. Error correction over the shares (they form a Reed-Solomon codeword) is not specified.

Once all polynomials `T_i_0`, `T_i_1`, ..., `T_i_(m-1)` are interpolated, the `SSA_Priv_i_0`, ..., `SSA_Priv_i_(m-1)` are determined. `B` SHOULD
release the coefficient commitments and the collected shares of a polynomial as soon as it is interpolated and checked, since neither is needed
afterwards.

The `SSA_Priv_i` is the sum `b_i + SSA_Priv_i_0 + SSA_Priv_i_1 + ... + SSA_Priv_i_(m-1)`, where `b_i` is the value generated in Section 2.3.2.

### 2.3.7 Expressed data quota

The `m`, `t+1` and `surplus` values of Section 2.3.2 constitute a _quota_ of data associated with `SSA_i`:

- `B` needs `t+1` distinct valid shares for each of the `m` polynomials before it can compute `SSA_Priv_i`, so it has to use at least `m*(t+1)`
  share-carrying SURBs.
- `A` emits its `surplus` shares whether or not any are lost, so `B` serves `m * (t+1+surplus)` packets per `SSA_i`.
- The quota in bytes is `Q = m * (t+1+surplus) * U`, where `U` is the number of payload bytes priced per packet (Appendix 1).
- Every packet `B` sends to `A` over a share-carrying SURB uses up one packet of the quota, including fill: fill completes a funded SSA when the
  application sends too little.
- `B` MAY send fill while it holds share-carrying SURBs of a funded SSA, also after the Session has closed.

Acceptance at Session start:

- `A` advertises `m`, `t+1` and `surplus` before the PIX protocol starts (Appendix 2).
- `B` MUST refuse the Session (`UnacceptablePixParams`) if `m` or `t+1` exceed the dimensions it can reconstruct with, or if no batch size `n` it is
  willing to request puts `n * Q` inside the range of quotas it serves.
- Otherwise `B` accepts the advertised values unchanged, picks the smallest such `n` (Section 2.3.8) and echoes the values in every
  `ExitCommitmentRequest`.

Only the quota is economically meaningful; the split between `m` and `t+1` changes the parties' costs (Appendix 4).

The Exit does not choose the parameters, so an Entry MAY be refused service but cannot be made to accept a quota it did not propose. An Exit that
echoes different values is rejected at step 3b of Section 2.3.1.

### 2.3.8 Batches and successor requests

Batches:

- An `ExitCommitmentRequest` requests a batch of `n >= 1` SSAs. `B` fixes `n` at Session start (Section 2.3.7).
- `A` MAY refuse a batch larger than it accepts, by terminating the Session (`UnacceptablePixParams`).
- `B` SHOULD NOT hold more than two batches whose SSAs are not yet recovered, that is at most one batch requested ahead of the one being served.

Successor request at the Exit:

- `B` MUST NOT request the next batch before at least `ceil(0.85 * m)` polynomials of the last SSA of the current batch are recovered. This 0.85 is a
  protocol floor: `B` MAY ask later, never earlier.

Admission at the Entry. Let `w` be the highest index `A` has committed under `P`, and `E` the number of shares of one SSA, `m * (t+1+surplus)`. `A`
admits a request whose lowest index is above `w` only if both hold:

1. `A` is emitting shares of SSA `w` and has emitted at least `E_min` of them. `E_min` is the fewest shares, in `A`'s emission order, after which
   `ceil(0.85 * m)` polynomials of that SSA can each have `t+1` shares.
2. The packets `A` has received from `B` under `P` since its first commitment under `P` number at least `R = max(1, floor(mu - 4 * sigma))`, where
   `T = (w - 1) * E + E_min`, `mu = T * (1 - L)`, `sigma = sqrt(T * L * (1 - L))` and `L` is the tolerated share loss of `params` (Appendix 2).

Both conditions are void for the opening request (no commitment under `P` yet). `A` MUST drop a request that fails them without reply, and MUST NOT
terminate the Session for it.

Repeats and stale requests (requests are idempotent):

- A request whose lowest index equals the lowest index of the batch `A` committed to last is a repeat. `A` MUST NOT generate new commitments or
  allocate again for it.
- If a repeat arrives more than 3 s (RECOMMENDED) after `A` last sent that batch's `EntryCommitment` messages, `A` SHOULD send them again. This counts
  against the limit of Section 2.3.9.
- Any other request whose lowest index is at or below `w` MUST be dropped without reply.

Re-sends by the Exit. A request is answered once `B` holds an `EntryCommitment` message for every SSA of its batch. `B` SHOULD re-send an unanswered
request unchanged:

- the opening request up to 2 times, RECOMMENDED 3 s and 9 s after the first send, and not after its commitment deadline;
- a successor request every 3 s (RECOMMENDED) while an earlier batch is still being served; each re-send moves the commitment deadline of the SSAs
  that have no `EntryCommitment` message yet to at least now plus the commitment deadline (Section 2.3.12).

### 2.3.9 Commitment retransmission

- If part of `EntryCommitment_i` has arrived and nothing more for 3 s (RECOMMENDED), `B` SHOULD send a retransmission request: an
  `ExitCommitmentRequest` that names, per SSA, the runs of polynomial indices whose constant-term commitments it lacks, and requests no new SSA and
  carries no `Data_i` (RFC-0009 `SsaRequest`).
- `A` answers with `EntryCommitment_i_0` messages carrying the same commitments and the same `PoK_i` as the original. `A` MUST NOT generate new
  commitments or allocate again.
- `A` MAY refuse to answer more than 8 retransmission requests per SSA (RECOMMENDED limit). A request that selects nothing still counts.
- `B` MUST accept a re-delivered commitment identical to the one it holds as a no-op, and MUST reject a different commitment for a filled slot by
  discarding the message.
- Retransmission requests are not subject to the admission rule of Section 2.3.8.

### 2.3.10 Pseudonym continuity and resume

- All PIX state is per pseudonym `P`: the indices committed, the polynomials and commitments, and the packet count of Section 2.3.8.
- `A` MUST NOT commit to `i = 1` again under a pseudonym it has committed under before; a fresh Session needs a new pseudonym.
- When a Session is resumed (RFC-0009 `SessionResumed`), both parties keep the PIX state of `P` and continue it. `B` sends no new opening request; its
  next request is the successor of the batches already committed.
- `B` resumes only under the same `params` and batch size as the original Session.
- If `B` refuses a resume (`NotResumable`), or answers it with a fresh Session, `A` MUST forget the PIX state of `P` and continue under a new
  pseudonym.

### 2.3.11 Error signalling

PIX uses these RFC-0009 `SessionError` codes:

| Sender | Code                        | When                                                                                                                    |
| ------ | --------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `B`    | `UnacceptablePixParams` (3) | refusing an offer: invalid `params`, a foreign curve, a quota outside its range, a 0-hop return path; no `Data_i` for an SSA |
| `B`    | `Busy` (2)                  | `W` did not produce `Data_i` in time                                                                                    |
| `B`    | `DepositNotReceived` (6)    | the allocation was not observed by the deposit deadline                                                                 |
| `B`    | `Unknown` (0)               | any other PIX termination: a failed check, a failed `PoK_i`, a commitment deadline, shares served out of order           |
| `A`    | `UnacceptablePixParams` (3) | `A` terminates on a request it refuses (Section 2.3.1 step 3, Section 2.3.8)                                            |
| both   | `NotResumable` (5)          | Section 2.3.10                                                                                                          |

### 2.3.12 Timers and limits

`B` SHOULD enforce these limits; `n` is the batch size:

| Limit                    | Rule                                                                                                     | RECOMMENDED value                         |
| ------------------------ | -------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Commitment deadline      | terminate if `EntryCommitment_i` is not complete within `n` times this after the request                 | 20 s                                      |
| Deposit deadline         | terminate (`DepositNotReceived`) if `SSA_i` is not funded within `n` times this after `B` derived it     | 60 s                                      |
| Recovery idle            | terminate if a funded SSA receives no share for this long while `B` serves packets; re-armed otherwise   | 60 s                                      |
| Share silence            | where `B` sends fill: terminate if the funded front SSA receives no share for this long                  | 360 s                                     |
| Recovery hard limit      | terminate if an SSA is not recovered within this after it became the front SSA                           | 4 h                                       |
| Service before funding   | serve at most this many packets while the front SSA is not funded                                        | 10 000 packets                            |
| Service without progress | stop serving after this many packets without a share arriving for the funded front SSA                   | 2 048 packets                             |
| Re-sends and re-requests | Sections 2.3.8 and 2.3.9                                                                                 | 3 s; opening request: 2 re-sends          |

`A` SHOULD apply the 3 s repeat grace of Section 2.3.8 and MAY apply the retransmission limit of Section 2.3.9 (8 per SSA).

# 3 Security Considerations

- **Scope of the proof.** PIX proves that `B` handed reply packets to the first return-path relayer, not that `A` received them. End-to-end delivery
  would require an additional acknowledgement signed by `A`.
- **Group elements.** Every received group element MUST be checked to lie in the large order (sub)group before use (Section 2.3.1, steps 3a and 8b),
  as a small-order or invalid point can make verification unsound. Coefficient commitments and Exit commitments equal to the identity element MUST
  be rejected.
- **Griefing by the Entry.** `A` can make `B` serve traffic it never pays for, by not allocating or by sending corrupt or too few shares. `B` bounds
  this with the limits of Section 2.3.12 and by terminating on the first failed check (Sections 2.3.5 and 2.3.6).
- **Out-of-order serving by the Entry.** An Entry that spread a batch's shares over all its SSAs could take up to `n` quotas of service and complete
  none. The emission order of Section 2.3.1 and the Exit's check of it bound this (Appendix 2).
- **Withholding by the Exit.** `B`'s own first return relayer can acknowledge a packet, which unlocks its share, and then drop it, so `A` cannot tell
  withheld packets from lost ones. The admission rule of Section 2.3.8 still admits every successor while `B` withholds up to about `L` of the packets
  it measures, plus the `4 * sigma` margin (about 50.6 % at the defaults, Appendix 4). An Entry that wants a tighter bound buys less `surplus`.
- **Price disagreement.** An allocation below the amount `B` requires is never treated as funded. `B` terminates, and since `A` does not know `b_i`,
  neither party can withdraw it. `A` MUST NOT allocate less than the agreed amount (Section 2.2).
- **Resume takeover.** `B` authorises a resume by the pseudonym `P` alone (Section 2.3.10). A party that learns `P` can take over `A`'s funded PIX
  state at `B`. Binding a resume to a secret of the original Entry is not yet specified.
- **Anonymity.** `B` learns only `P`, `params`, the commitments and the shares. Unlinking payer and payee rests entirely on `W` (Section 2.2).

# 4 Update Log

- v0.7.0 (2026-12-15): Follows hoprnet master 85566e47e2. Added batches, the 0.85 successor floor and the Entry's admission rule (Section 2.3.8),
  commitment retransmission (2.3.9), pseudonym continuity and resume (2.3.10), error codes (2.3.11) and timers (2.3.12). Shares of an SSA come before
  any share of a later SSA. Every failed share check, interpolation or `PoK_i` ends the Session; identity commitments are rejected; the return path
  needs at least one hop. `W` gains `DepositData` and `NotifyDeposit`. Defaults are now `m = 4096`, `t+1 = 32`, derived `surplus = 79`. The cost
  model, detection latency, commitment sizes and lifetimes moved to Appendix 4 (informative). Appendix 3 now follows the HOPR Curvy pool.

# 5 References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Faz-Hernandez, A., et al. (2023). [Hashing to Elliptic Curves](https://www.rfc-editor.org/rfc/rfc9380.html). _IETF RFC 9380_.

[03] O'Connor, J., Aumasson, J.-P., Neves, S., & Wilcox-O'Hearn, Z. (2021).
[BLAKE3: One function, fast everywhere](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf). _BLAKE3 specification_.

[04] Nir, Y., & Langley, A. (2018). [ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439.html). _IETF RFC 8439_.

# Appendix 1

The HOPR PIX is the following instantiation of PIX:

- `C` is BabyJubJub. An alternative instantiation over secp256k1 is also defined; the two are not interoperable and the choice is fixed at build time.
  The curve identifier in `params` (Section 2.3.2) is `0` for BabyJubJub and `1` for secp256k1.
- `H` is Blake3_256
- `E/D` is the IETF ChaCha20 stream cipher [04], with a 96-bit nonce `iv` and a 256-bit key `k`.
- `KDF` is instantiated using Blake3 in key derivation mode [03], where the optional salt `s` is appended to the key material `k`: `KDF(c,k,s)` =
  `blake3_derive_key(c, k || s)`. If `s` is omitted: `KDF(c,k) = blake3_derive_key(c,k)`. For a share, the extendable output is read for 44 bytes:
  `iv` (12 bytes) `||` `k` (32 bytes).
- `HS` is instantiated via `hash_to_scalar` using `expand_message_xmd` with Blake3_256 as defined in [02]. The message `m` and the binding data `d`
  are concatenated as the hash input, and the domain-separation tag is the concatenation of a fixed suite identifier and `t`. The suite identifier is
  the ASCII string `BabyJubJub_XMD:BLAKE3_SSWU_RO_`, or `Secp256k1_XMD:BLAKE3_SSWU_RO_` for the secp256k1 instantiation. It is a fixed constant of the
  protocol and MUST NOT be derived at runtime. Unlike `hash_to_field` in [02], the expansion length is `L = 32` bytes, and the expanded bytes are
  reduced modulo the group order as a little-endian integer for BabyJubJub and a big-endian integer for secp256k1. For BabyJubJub this leaves the
  output ≈ 0.5% from uniform in statistical distance, which is accepted, as `HS` outputs need only be unpredictable and distinct. `SSWU` in the suite
  identifier is a label only; `HS` applies no curve map.
- Field elements (`x`, `y`, `z`, `b_i`) are encoded in 32 bytes, little-endian for BabyJubJub and big-endian for secp256k1. Group elements are encoded
  in compressed form.
- The deposit address of `SSA_i` is derived from the group element by the privacy pool's own address convention: for secp256k1 it is the Ethereum
  address of the corresponding public key; for BabyJubJub it is the encoded public key itself.
- The commitment mode (Section 2.3.3) is **constant-term mode**.

Encoded sizes for the BabyJubJub instantiation (secp256k1 in parentheses where it differs):

| Value                                         | Size          |
| --------------------------------------------- | ------------- |
| `EncodedPoint` (compressed group element)     | 32 bytes (33) |
| Field element / scalar (`x`, `y`, `z`, `b_i`) | 32 bytes      |
| `ProofOfKnowledge` (`R` then `z`)             | 64 bytes (65) |
| `EncryptedShare_i_u` (`i`, `u`, then `E_y`)   | 38 bytes      |

The SURB's additional recipient data is `PoRValues` (54 bytes) `||` `EncryptedShare_i_u` (38 bytes) `||` SURB generation (1 byte), 93 bytes in total.

Implementation limits and defaults:

| Parameter                                 | Default                 | Permitted range |
| ----------------------------------------- | ----------------------- | --------------- |
| `m` (polynomials per SSA)                 | 4096                    | 1 .. 16192      |
| `t+1` (shares per polynomial)             | 32                      | 2 .. 255        |
| `surplus` (surplus shares per polynomial) | 79 (derived, see below) | 0 .. 255        |

Default `surplus`: the smallest value, at most 255, for which an SSA of `m` polynomials recovers with probability at least 0.99 when each share is lost
independently with probability 0.5:

```
F(s, l)  = P[ Binomial(t+1+s, 1-l) < t+1 ]        // one polynomial falls short
rec(s, l) = (1 - F(s, l))^m                       // every polynomial recovers
surplus  = min { s in 0..255 : rec(s, 0.5) >= 0.99 }, or 255 if none
```

The quota is priced at `U = 1452` bytes per packet, the HOPR Session MTU (see RFC-0008), independently of the HOPR packet payload size. With the
defaults, one SSA covers `4096 * (32 + 79) = 454 656` packets, `454 656 * 1452` bytes ≈ 629.6 MiB.

# Appendix 2

The HOPR PIX is instantiated in conjunction with the Start and Session protocol, as per RFC-0009 and RFC-0008:

- The Session ID is `A`'s 10-byte pseudonym `P` (RFC-0009). Those 10 bytes are the `P` input of `HS`, `KDF` and `PoK`.
- `ExitCommitmentRequest` is the RFC-0009 `SsaRequest`; `EntryCommitment_i_r` is `SsaCommit`; retransmission requests are `SsaRequest`s with missing
  runs. RFC-0009 defines the encodings.
- `Data_i` travels in `SsaRequest` as opaque bytes per SSA index.
- `A` advertises `params` (Section 2.3.2) in bits 127..96 of the `Additional Data` field of `StartSession` and sets the `UsePIX` capability bit
  (`0b0010_0000`). `B` echoes the same `params` in every `SsaRequest`.
- The price is `price_per_byte * Q`, computed by each side from a configured price per byte; it is not on the wire.

The HOPR instantiation makes these choices, in the terms of Section 2.3:

- **Commitment mode: constant-term.** The Entry emits only row `r = 0`; `SsaCommit` keeps its `r` field, and the Exit ignores messages with
  `r != 0` without decoding them.
- **Corrupt shares are adversarial.** The forward payload carrying a SURB has no MAC, but each hop transforms it with a wide-block PRP (RFC-0004), so
  tampering in transit randomises the whole SURB, its acknowledgement challenge included. A share is decrypted only with an `ack_secret` that matches
  its SURB's challenge (RFC-0005), so a garbled SURB yields a lost share, never a decryptable corrupt one. A share that fails to interpolate therefore
  comes from the Entry, which forfeits an allocation it has already made; this is why constant-term mode gives up fault isolation.
- **Failure tolerance: zero.** The Exit terminates the Session on the first failed check (Sections 2.3.5 and 2.3.6).
- **Batches.** The Exit uses the smallest `n` up to its configured maximum (default 1, at most 9) with `n * Q` inside its quota range (default
  `Q_default / 4 ..= Q_default`, ≈ 157.4 to 629.6 MiB). The Entry accepts at most 2 SSAs per `SsaRequest`.
- **Early recovery threshold.** The Exit requests the next batch once 85 % of the polynomials of the last SSA of the current batch are recovered
  (the floor of Section 2.3.8; an operator MAY raise it).
- **Emission order.** The Entry emits the shares of the front SSA round-robin over a window of `W = min(512, polynomials of the front SSA not yet
  exhausted)` polynomials, in index order, and drops a polynomial after its `t+1+surplus`-th share. The window never crosses into a later SSA.
- **`E_min` under this order** (Section 2.3.8), with `N = ceil(0.85 * m)`, `W0 = min(512, m)`, `J = floor((N - 1) / W0) * W0` and
  `W1 = min(W0, m - J)`:

  ```
  E_min = J * (t+1+surplus) + t * W1 + (N - J)
  ```

- **Tolerated share loss `L`** (Section 2.3.8): the largest `l` with `rec(surplus, l) >= 0.99` (Appendix 1), found by bisection to 2^-60.
- **Out-of-order check.** The Exit terminates the Session (`Unknown`) when more than 25 % of the useful shares received since the front SSA took the
  front belong to other SSAs, judged once at least 16 384 useful shares have arrived.

# Appendix 3

The privacy pool `W` (Section 2.2) MAY be realised by the Curvy shielded pool, with `C` = BabyJubJub (Appendix 1). This appendix describes the HOPR
Curvy pool. The zero-knowledge circuits and the note hash are part of Curvy and are not verified here.

| `W` operation   | Curvy realisation                                                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `Deposit`       | `A` shields tokens (wxHOPR on Gnosis) from its Safe into the pool, as funding notes owned by `A`'s pool identity.                       |
| `DepositData`   | `B` mints a scan identity `(K, V)` per `(P, i)`: `K` a compressed secp256k1 point (33 bytes), `V` a compressed BN254 G1 point (32 bytes). `Data_i = K \|\| V`, 65 bytes. |
| `Allocate`      | `A` spends funding notes in a zero-knowledge proof and creates a note owned by `SSA_i` (the BabyJubJub point), sealed for `(K, V)`.      |
| `NotifyDeposit` | `B` finds the note with its view secret. A note counts once it is committed to the notes tree and final; the notes of `SSA_i` add up.    |
| `Withdraw`      | `B` proves knowledge of `SSA_Priv_i` in a zero-knowledge proof and sends all notes of `SSA_i` to an Ethereum address.                   |

- On chain a note shows its id, the encrypted amount and token, an ephemeral key and a view tag; a spend publishes the `nullifier` of each note. The note id binds the
  owner to a per-note shared secret.
- Proofs are made by the pool client. A relayer MAY submit them, so the node does not appear as a transaction sender; a shield from the Safe is a
  public transaction.
- `B` keeps the view secret of `(K, V)` until it has withdrawn. The scan identity lets `B` find a note before it holds `SSA_Priv_i`; only
  `SSA_Priv_i` can spend it.
- `A` allocates once per `(P, i)`. `B` sums every note of `SSA_i` and withdraws them together; a note arriving after the withdrawal is lost.
- The funds always leave the pool to an Ethereum address (HOPR: the node's Safe); they are not moved to another note. Several SSAs are withdrawn in
  separate transactions.
- BabyJubJub is required because the withdrawal proof works over the SSA key, and secp256k1 is too costly inside zero-knowledge proofs. The secp256k1
  instantiation uses Ethereum addresses as deposit addresses and has no anonymous pool in HOPR.

# Appendix 4 (informative)

**Cost of the `m` / `t+1` split.** In full-matrix mode:

- commitment transfer, storage and ingest are `m * (t+1)` group elements, invariant in the split;
- share verification is `O(t)` scalar multiplications per share, so it grows linearly in `t`.

The split should keep `t` as small as the tolerance for lost and unverifiable shares allows. In constant-term mode:

- commitment transfer, storage and ingest are `m` group elements;
- validity checking is one scalar multiplication per polynomial, `m` in total;
- interpolation is `O(t^2)` field operations per polynomial, `m * (t+1) * t` in total, far cheaper than group operations;
- a faulty share is detected after `t+1` shares of its polynomial.

The split balances group operations, which scale with `m`, against field operations and detection latency, which scale with `t`. Implementations
should measure where the optimum lies.

**Figures at the HOPR defaults** (`m = 4096`, `t+1 = 32`, `surplus = 79`, BabyJubJub):

| Figure                                                              | Value                                      |
| ------------------------------------------------------------------- | ------------------------------------------ |
| Packets per SSA, `E`                                                | 454 656                                    |
| Quota `Q`                                                           | 660 160 512 bytes ≈ 629.6 MiB              |
| Constant-term commitments per SSA                                   | 4096, ≈ 131 KB                             |
| Full-matrix commitments per SSA                                     | 131 072, ≈ 4.2 MB                          |
| Tolerated share loss `L`                                            | ≈ 0.503                                    |
| `E_min`                                                             | 357 274 shares (78.6 % of `E`)             |
| `R` for the first successor (`w = 1`)                               | 176 411 packets (38.8 % of `E`)            |
| Share of the measured packets the Exit can withhold (`1 - R / T`)   | ≈ 50.6 %                                   |

**Detection latency.** A corrupt share is detected when its polynomial reaches `t+1` shares. Under the HOPR emission order that is at most
`(t+1) * 512 = 16 384` packets into the polynomial's window. A dishonest Entry can place the corrupt polynomial in the last window of an SSA; it has
then funded the SSA and forfeits it.

**Commitment lifetimes (HOPR).** The Exit discards an incomplete `EntryCommitment_i` after 2 minutes, and an SSA's reconstruction state after
30 minutes without an acknowledged share.
