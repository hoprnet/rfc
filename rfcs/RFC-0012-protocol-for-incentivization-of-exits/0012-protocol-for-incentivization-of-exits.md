# RFC-0012: Protocol for Incentivization of eXits

- **RFC Number:** 0012
- **Title:** Protocol for Incentivization of eXits
- **Status:** Draft
- **Author(s):** Lukas Pohanka (@NumberFour8), Qianchen Yu (@QYuQianchen)
- **Created:** 2025-03-28
- **Updated:** 2026-12-17
- **Version:** v0.8.0 (Draft)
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

- RFC-0004 and RFC-0005 incentivise the relays of mixnet traffic; its recipient, the Exit node, earns nothing in-protocol.
- An Entry node may ask the Exit to act on its behalf, e.g. to serve traffic back to it.
- PIX is a sub-protocol through which the Entry pays the Exit, conditional on the traffic the Exit returns (Section 1.3).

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

- `M_i_0_u` denotes the commitment to the constant term of polynomial `u` of `SSA_i` (Section 2.3.3). Commitments to the other coefficients
  (full-matrix mode) are informative only (Appendix 5).

- A **batch** is the set of SSAs requested by one `ExitCommitmentRequest` (Section 2.3.8).

- The **front SSA** of a pseudonym is its lowest-indexed SSA that is not yet recovered.

- **Fill** denotes RFC-0009 `KeepAlive` messages the Exit generates itself and sends to the Entry over SURBs, to use up a funded quota (Section
  2.3.7).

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

An instantiation of PIX fixes:

| Symbol                                 | Meaning                                                                                                                    |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `C`, `F`                               | a curve over the finite field `F` with a large-order (sub)group whose Diffie-Hellman problem has at least 128-bit security |
| `BP`                                   | the generator of that (sub)group                                                                                           |
| `EncodedPoint`                         | the wire encoding of a group element; SHOULD be compact (compressed)                                                       |
| `P[x, t]`                              | a polynomial of degree `t` over `F` in `x`                                                                                 |
| `H`                                    | a fixed-size cryptographic hash function                                                                                   |
| `E(iv, k, m)`, `D(iv, k, m)`           | symmetric encryption and decryption of `m` under key `k` and IV `iv`                                                       |
| `KDF(c, k, s)`                         | key derivation from high-entropy key material `k`, context string `c` and optional salt `s`, expanded to the output size   |
| `HS(m, d, t)`                          | hash to a field element of `F` from message `m`, binding data `d` (MAY be empty) and domain-separation tag `t`             |
| `PoK(x, X, d)`, `PoKVerify(PoK, X, d)` | non-interactive proof of knowledge of `x` with `X = x * BP`, bound to `d`, and its verification (Section 2.3.3.1)          |
| `W`                                    | the privacy pool (Section 2.2)                                                                                             |

PIX runs between the Entry node `A` (client), the Exit node `B` (server) and `W`, to meet the goals of Section 1.3. `A` and `B` are HOPR nodes
(RFC-0002).

Path rules:

- The return path from `B` to `A` MUST have at least one intermediate hop: on a 0-hop return path no relayer discloses `ack_secret` (RFC-0005), so no
  share can be decrypted. The forward path is unrestricted.
- `A` MUST NOT offer PIX with a 0-hop return path.
- `B` MUST refuse a PIX offer whose return path has 0 hops (`UnacceptablePixParams`, Section 2.3.11).
- `B` MUST ignore a share carried by a 0-hop SURB (RFC-0004).

## 2.2 Privacy Pool operations

The Privacy Pool `W` is abstracted out from this RFC as a black-box offering these operations:

| Operation                                             | Caller | Effect                                                                                                 |
| ----------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------ |
| `Deposit(Amount) -> Deposit_Handle`                   | `A`    | Puts funds into `W`, ahead of any Session; `Deposit_Handle` is abstract (e.g. a zero-knowledge note).  |
| `DepositData(P, i) -> Data_i`                         | `B`    | Produces opaque, pool-specific data for one SSA. `B` sends it to `A` with the `ExitCommitmentRequest`. |
| `Allocate(Amount, Deposit_Handle, Address, Data_i)`   | `A`    | Moves `Amount` of a deposit to `Address`, using `Data_i`.                                              |
| `NotifyDeposit(Address, MinAmount)`                   | `B`    | Completes once the allocations to `Address` add up to at least `MinAmount`.                            |
| `Withdraw(Address, PkPoP_Address, WithdrawalAddress)` | `B`    | Moves the allocations of `Address` to `WithdrawalAddress`, given a proof of possession of its key.     |

To satisfy the goals of PIX in Section 1.3, `W` MUST ensure the anonymity of the depositor and allocator towards the withdrawer. The use of a
`Deposit_Handle` MUST NOT be linkable to the Entry node.

The price of a quota (Section 2.3.7) is not carried by this protocol:

- `A` and `B` MUST agree on it before `A` allocates, e.g. via a published price. It MAY differ between pools (Section 2.2.1).
- `A` MUST allocate at least the price to each `SSA_i`.
- `B` treats `SSA_i` as funded once `NotifyDeposit(SSA_i, price)` completes.

### 2.2.1 Pool selection

A network MAY run several pools. Each has a pool id, an unsigned 8-bit integer assigned by the registry of Appendix 6; id 0 is the network's original
pool.

- All pools of a network share the instantiation of Section 2.1, and with it the form of `SSA_i` and `SSA_Priv_i`. They MAY differ in `Data_i` and in
  how they realise the operations above.
- `A` chooses the pool `W` of a Session and names it by its id at Session start (Appendix 2). It MUST NOT name an id the registry has not assigned.
- `B` MAY serve any number of pools, each at its own price and with its own range of quotas (Section 2.3.7). It MUST refuse a Session that names a
  pool it does not serve (`UnacceptablePixParams`, Section 2.3.11).
- `B` does not confirm the pool: its first `ExitCommitmentRequest` is its agreement to the pool `A` named, and every `Data_i` under `P` is that
  pool's.
- `W` is fixed for the pseudonym `P` (Section 2.3.10): `A` allocates in it, and `B` watches (`NotifyDeposit`) and withdraws in it, and in no other
  pool.

## 2.3 Protocol flow

- `A` deposits into `W` (`Deposit`), typically before it knows `B`, and keeps the `Deposit_Handle`.
- `A` MAY then start a Session with `B` (RFC-0009), proposing the PIX parameters and naming the pool (Section 2.2.1, Appendix 2).
- The binding uses `A`'s return-path pseudonym `P` (RFC-0004), fixed for the Session; all PIX state is kept per `P` (Section 2.3.10).
- The agreements `SSA_Agreement_1`, `SSA_Agreement_2`, ... follow.

### 2.3.1 The `SSA_Agreement_i`:

1. The `B` sends the `ExitCommitmentRequest_i`.
2. If `A` never receives `ExitCommitmentRequest_i` from `B`, it MUST not carry on with the next steps.
3. Upon receiving `ExitCommitmentRequest_i` (Section 2.3.2), `A` MUST check, in this order:
   - a) the batch holds no more SSAs than `A` accepts (Section 2.3.8);
   - b) `params` equals the value `A` proposed at Session start (Section 2.3.7);
   - c) the request passes the admission rule of Section 2.3.8;
   - d) `ExitCommitment_i` decodes to a point of the large order (sub)group of `C` and is not the identity element.

   If a), b) or d) fails, `A` MUST terminate the Session. If c) fails, `A` MUST drop the request without reply and skip d). Otherwise `A` MUST respond
   with `EntryCommitment_i`.
4. `A` computes its own half of the SSA as `EntryCommitment_i = M_i_0_0 + M_i_0_1 + ... + M_i_0_(m-1)`, i.e. the sum of the commitments to the
   constant terms of all `m` polynomials, and the corresponding `PoK_i` (see Section 2.3.3.1). `A` knows the discrete logarithm of
   `EntryCommitment_i`, namely `SSA_Priv_i - b_i`.
5. `A` constructs the `EntryCommitment_i` message and sends it to `B`.
6. `A` creates `SSA_i = EntryCommitment_i + ExitCommitment_i` and performs `Allocate(Price, Deposit_Handle, SSA_i, Data_i)` with `W`. `A` MUST NOT
   allocate before the whole `EntryCommitment_i` message has been sent, so that `B` can derive `SSA_i` when the funds appear.
7. `B` SHOULD terminate the Session if `EntryCommitment_i` is not complete by the commitment deadline (Section 2.3.12).
8. On receiving `EntryCommitment_i`, `B` MUST, in this order:
   - a) check that every polynomial index is below `m` (the degree is not observable and is taken from `params`);
   - b) check that every commitment decodes to a point of the large order (sub)group of `C` and is not the identity element;
   - c) once all `m` constant terms are in, compute `EntryCommitment_i = M_i_0_0 + M_i_0_1 + ... + M_i_0_(m-1)` and verify
     `PoKVerify(PoK_i, EntryCommitment_i, P || i)`; if it fails or no `PoK_i` was received, `B` MUST NOT derive a deposit address for `SSA_i` and MUST
     terminate the Session;
   - d) create `SSA_i = EntryCommitment_i + ExitCommitment_i`;
   - e) store `A`'s pseudonym `P` and the commitments `M_i_0_u`;
   - f) await the allocation to `SSA_i` (`NotifyDeposit`).

   On a failure of a) or b), `B` MUST discard the message and continue: a retransmission (Section 2.3.9) can still deliver a valid one, and step 7
   applies.

`B` MAY withhold service until the allocation in step 8f is observed, or serve a bounded amount before it (RECOMMENDED: none, Section 2.3.12). `B`
SHOULD terminate the Session if the allocation is not observed by the deposit deadline (Section 2.3.12).

The communication between `A` (with pseudonym `P`) and `B` continues as specified in the HOPR protocol (RFC-0004), with these additional rules:

- While `A` has shares left, it MUST attach one `EncryptedShare_i_u` to each SURB it sends to `B` under `P` (Section 2.3.4), `t+1+surplus` shares for
  each `u = 0..m`.
- `A` MUST emit all `m*(t+1+surplus)` shares of `SSA_i` before any share of a later SSA. `B` MAY terminate the Session if `A` does not (Appendix 2).
- `B` uses the SURBs of `P` in the order RFC-0004 §4.3 requires: share-carrying SURBs first, oldest first.
- Once the first relayer of the return path acknowledges the packet, `B` decrypts `EncryptedShare_i_u` into `Share_i_u` (Section 2.3.5).
- `B` MUST validate every `Share_i_u` as in Sections 2.3.5 and 2.3.6.
- `B` MUST stop fill when it terminates the Session itself; it MAY drain only after a close it did not initiate (Section 2.3.7). It need not discard
  the SURBs of `P`.
- Once `B` holds `t+1` distinct shares for some `i` and `u`, it MAY turn them into `SSA_Priv_i_u` (Section 2.3.6). Shares are distinct when their `x`
  values differ; a repeated `x` MUST be discarded.
- Once `SSA_Priv_i_u` is recovered for each `u = 0..m`, `B` computes `SSA_Priv_i = b_i + SSA_Priv_i_0 + SSA_Priv_i_1 + ... + SSA_Priv_i_(m-1)`.
- `B` MAY compute `PkPoP_SSA_i` from `SSA_Priv_i` and perform `Withdraw(SSA_i, PkPoP_SSA_i, WithdrawalAddress)` with `W`.
- `B` SHOULD request `SSA_(i+1)` before `SSA_i` is recovered, under the rules of Section 2.3.8, so that the commitment exchange overlaps the tail of
  the current agreement.
- `B` MUST NOT use `i = 2^32-1`. When no index is left, `B` MUST terminate the Session; `A` has to start over under a new pseudonym.
- `A` MUST make a new `Deposit` once its earlier deposits are allocated.

The following sections give details how are the individual steps from the `SSA_Agreement_i` achieved.

### 2.3.2 Generation of `ExitCommitmentRequest_i` at the Exit

For each SSA `i` of a request, `B`:

1. chooses a random scalar `b_i` (CSPRNG) and computes `ExitCommitment_i = b_i * BP`;
2. stores `b_i` under `(P, i)`;
3. obtains `Data_i = DepositData(P, i)` from `W`.

Index rules:

- `i` is an unsigned 32-bit integer and MUST be non-zero; 0 is the "no share attached" marker (Section 2.3.5).
- `B` assigns `i`. A request for new SSAs MUST use indices strictly greater than every index `B` has requested under `P` before.
- `B` SHOULD assign consecutive indices starting at 1; a gap raises the service `A` demands before admitting a successor (Section 2.3.8).
- A repeated request (Section 2.3.8) and a retransmission request (Section 2.3.9) reuse earlier indices.

The number of polynomials `m`, the shares per polynomial `t+1` and the surplus shares per polynomial `surplus` (Section 2.3.4) are proposed by the
Entry at Session start (Appendix 2). The Exit either accepts them or refuses the Session (Section 2.3.7). The Exit MUST echo the accepted values
unchanged in every `ExitCommitmentRequest`, and the Entry MUST terminate the Session if they differ from what it proposed. An implementation MAY
impose tighter bounds than the field widths below (see Appendix 1).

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

`A` processes each entry as an `ExitCommitmentRequest_i`, all or nothing: it checks every entry (Section 2.3.1 step 3) before it commits to any. A
retransmission request (Section 2.3.9) carries missing runs instead of entries (RFC-0009 §4.8, MissingRuns).

### 2.3.3 Generation of `EntryCommitment_i` at the Entry

Once it has checked the request (Section 2.3.1 step 3), `A`:

1. generates `m` polynomials `T_i_u[x] = T_i_u_0 + T_i_u_1 * x + ... + T_i_u_t * x^t`, `u = 0..m`, each with `t+1` random coefficients from `F`
   (CSPRNG), and stores them under `P`;
2. commits to each constant term: `M_i_0_u = T_i_u_0 * BP`. Only constant terms are committed to (other coefficients: Appendix 5).

Share validity is checked per polynomial after interpolation, by opening `M_i_0_u` (Section 2.3.6); a faulty share is detected only after `t+1` shares
of its polynomial and cannot be singled out.

```
struct EntryCommitment_i {
	P: Pseudonym,
	i: u32,
	PoK_i: ProofOfKnowledge,
	M_i_0: [EncodedPoint; m]
}
```

The message does not fit in one HOPR packet in general, so `A` SHOULD split it into messages that each carry a slice of `M_i_0`:

```
struct EntryCommitment_i_r {
	P: Pseudonym
	i: u32,
	r: u16,                              // coefficient index; 0
	PoK_i: Option<ProofOfKnowledge>,
	M_i_r: slice of M_i_0, each commitment with its polynomial index
}
```

- `A` sends these messages with `r = 0`. `B` MUST ignore any message with `r != 0`, SHOULD do so without decoding it, and MUST NOT treat it as an
  error.
- Each message carries the polynomial index with every commitment; the arrival order does not matter.
- `PoK_i` is present exactly when `r = 0`. `A` MUST attach the same `PoK_i` to every message, so no single lost message strands the agreement.
- `B` keeps the first `PoK_i` it receives for an SSA, even from a message it then discards (Section 2.3.1 step 8), and ignores the rest.
- Implementations MAY deny `t` and `m` for which a single message could carry no commitment.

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

### 2.3.4 Generation of `EncryptedShare_i_u` at the Entry

Share rules:

- `EncryptedShare_i_u` is a share of polynomial `u` (a `u16`) of `SSA_i` under `P`.
- `A` attaches shares to the SURBs it sends to `B` from the moment it has generated the polynomials of `SSA_i`, in the order of Section 2.3.1.
- Shares are not numbered on the wire: a share is identified by its `x` value, derived from the SURB it travels with.
- `A` emits `t+1+surplus` shares for each `u` and `i`. The `surplus` shares absorb lost shares and are part of the quota (Section 2.3.7).
- The surplus does not absorb a corrupt share, which is detected only after interpolation (Section 2.3.6).

To build `EncryptedShare_i_u` for `i > 0`, `0 <= u < m` and pseudonym `P`, `A`:

1. computes `x = HS(SenderKey, P || i || u, "HASH_SSA_POLY_SHARE_SCALAR")`, with `SenderKey` from the SURB the share will travel with (RFC-0004), `i`
   as a 32-bit and `u` as a 16-bit big-endian integer. If `x = 0`, the share MUST NOT be generated, as it would disclose the constant term;
2. evaluates `y = T_i_u[x]` over `F` (`|y| = |x|`), giving `Share_i_u`:

   ```
   Share_i_u {
   	i: u32,
   	u: u16,
   	y: [u8; |y|]
   }
   ```

3. derives `(iv, k) = KDF("HASH_SSA_POLY_SHARE", ack_secret, P || i || u)`, first `iv` then `k`, where `ack_secret` is the half-key that the first
   relayer of the return path from `B` to `A` discloses in its acknowledgement (RFC-0005);
4. encrypts `E_y = E(iv, k, y)`;
5. builds:

   ```
   EncryptedShare_i_u {
   	i: u32,
   	u: u16,
   	E_y: [u8; |E_y|]
   }
   ```

Placement:

- `EncryptedShare_i_u` is the SURB's PIX slot, after `PoRValues` (RFC-0004), its members encoded in the order given.
- Every SURB carries the slot; a SURB without a share carries it zeroed, so its `i` is 0.
- Only `E_y` is encrypted; `i` and `u` travel in the clear, as `B` needs them before it holds `ack_secret`.

### 2.3.5 `EncryptedShare_i` decryption and verification

The share slot of every SURB is interpreted as `EncryptedShare_i_u`. If `i` is 0, or the SURB's return path has 0 hops, the SURB MUST be used as if it
carried no share.

1. On receiving the SURB, `B` MAY compute `x` (Section 2.3.4); it needs only `SenderKey`, `P`, `i` and `u`.
2. `B` uses the SURB; the first relayer of the return path acknowledges (RFC-0005), disclosing `ack_secret`.
3. `B` derives `(iv, k)` as in Section 2.3.4 and computes `Share_i_u = D(iv, k, E_y)`.
4. `B` MUST check the share:

| Check | Rule                                                                                     | On failure                                  |
| ----- | ---------------------------------------------------------------------------------------- | ------------------------------------------- |
| 1     | `i` names an SSA `B` requested under `P` that is live or the most recently recovered one | ignore the share                            |
| 2     | `EntryCommitment_i` is complete and accepted (Section 2.3.1, step 8)                     | retain the share until it is, then check it |
| 3     | `0 <= u < m`                                                                             | terminate the Session                       |
| 4     | `x` is not zero                                                                          | terminate the Session                       |
| 5     | `y` is the canonical encoding of an element of `F`; `y = 0` is valid                     | terminate the Session                       |
| 6     | no share with the same `x` was accepted for this `i` and `u`                             | discard the share                           |

Checks 3 to 5 apply to every share, including one that arrives after its polynomial was recovered.

A share that passes checks 1 to 6 is retained; Section 2.3.6 settles its validity.

### 2.3.6 Recovery of `SSA_Priv_i_u` and `SSA_Priv_i` at the Exit

1. With at least `t+1` distinct `(x, y)` pairs for `(i, u)` (Section 2.3.5), `B` interpolates `T_i_u` (Lagrange) and obtains its constant term,
   `SSA_Priv_i_u = T_i_u_0`.
2. `B` MUST check that it opens the constant-term commitment: `SSA_Priv_i_u * BP == M_i_0_u`.
3. If the opening or the interpolation fails, `B` MUST terminate the Session. Error correction over the shares is not specified.
4. With all `m` polynomials recovered, `SSA_Priv_i = b_i + SSA_Priv_i_0 + SSA_Priv_i_1 + ... + SSA_Priv_i_(m-1)`, with `b_i` from Section 2.3.2.

### 2.3.7 Expressed data quota

The `m`, `t+1` and `surplus` values of Section 2.3.2 constitute a _quota_ of data associated with `SSA_i`:

- `B` needs `t+1` distinct valid shares for each of the `m` polynomials before it can compute `SSA_Priv_i`, so it has to use at least `m*(t+1)`
  share-carrying SURBs.
- `A` emits its `surplus` shares whether or not any are lost, so `B` serves `m * (t+1+surplus)` packets per `SSA_i`.
- The quota in bytes is `Q = m * (t+1+surplus) * U`, where `U = 1452` is the number of bytes each packet counts for in the quota, a constant of this
  protocol.
- Every packet `B` sends to `A` over a share-carrying SURB uses up one packet of the quota, including fill: fill completes a funded SSA when the
  application sends too little.
- `B` MAY send fill while it holds share-carrying SURBs of a funded SSA.
- `B` MUST stop fill when it terminates the Session itself. After a close it did not initiate, it MAY drain: keep sending fill over the SURBs it holds
  until the funded SSA is complete.

Acceptance at Session start:

- `A` advertises `m`, `t+1` and `surplus` before the PIX protocol starts (Appendix 2).
- `B` MUST refuse the Session (`UnacceptablePixParams`) if it does not serve the pool `A` named (Section 2.2.1), if `m` or `t+1` exceed the dimensions
  it can reconstruct with, or if no batch size `n` it is willing to request puts `n * Q` inside the range of quotas it serves in that pool.
- Otherwise `B` accepts the advertised values unchanged, picks the smallest such `n` (Section 2.3.8) and echoes the values in every
  `ExitCommitmentRequest`.
- `B` cannot choose the parameters: an echo that differs from the offer is rejected at Section 2.3.1 step 3b. The costs of the `m` / `t+1` split are
  in Appendix 4.

### 2.3.8 Batches and successor requests

Batches:

- An `ExitCommitmentRequest` requests a batch of `n >= 1` SSAs. `B` fixes `n` at Session start (Section 2.3.7).
- `A` MAY limit the batch size it accepts, and refuses a larger batch by terminating the Session (`UnacceptablePixParams`, Section 2.3.1 step 3).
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
- `B` MUST accept a re-delivered commitment identical to the one it holds as a no-op. A different commitment for a filled slot MUST be discarded with
  its message, and the Session continues.
- Retransmission requests are not subject to the admission rule of Section 2.3.8.

### 2.3.10 Pseudonym continuity and resume

- All PIX state is per pseudonym `P`: the indices committed, the polynomials and commitments, and the packet count of Section 2.3.8.
- `A` MUST NOT commit to `i = 1` again under a pseudonym it has committed under before; a fresh Session needs a new pseudonym.
- When a Session is resumed (RFC-0009 `SessionResumed`), both parties keep the PIX state of `P` and continue it. `B` sends no new opening request; its
  next request is the successor of the batches already committed.
- `B` resumes only under the same `params`, pool and batch size as the original Session.
- `A` MUST forget the PIX state of `P` and continue under a new pseudonym when `B` refuses a resume (`NotResumable`), when the resume is answered with
  a fresh Session, or when `A` lacks its committed indices or its polynomial state for `P`; in the last two cases `A` MUST also close with
  `NotResumable`.

### 2.3.11 Error signalling

PIX uses these RFC-0009 `SessionError` codes:

| Sender | Code                        | When                                                                                                                                                   |
| ------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `B`    | `UnacceptablePixParams` (3) | refusing an offer: invalid `params`, a foreign curve, a pool it does not serve, a quota outside its range, a 0-hop return path; no `Data_i` for an SSA |
| `B`    | `Busy` (2)                  | `W` did not produce `Data_i` in time                                                                                                                   |
| `B`    | `DepositNotReceived` (6)    | the allocation was not observed by the deposit deadline                                                                                                |
| `B`    | `Unknown` (0)               | any other PIX termination: a failed check, a failed `PoK_i`, a commitment deadline, shares served out of order                                         |
| `A`    | `UnacceptablePixParams` (3) | `A` terminates on a request it refuses (Section 2.3.1 step 3)                                                                                          |
| both   | `NotResumable` (5)          | Section 2.3.10                                                                                                                                         |

### 2.3.12 Timers and limits

`B` SHOULD enforce these limits; `n` is the batch size. Service is the Session data `B` sends to `A`; fill and `ExitCommitmentRequest`s are not
service, though they use up quota (Section 2.3.7).

| Limit                    | Rule                                                                                                   | RECOMMENDED value                |
| ------------------------ | ------------------------------------------------------------------------------------------------------ | -------------------------------- |
| Commitment deadline      | terminate if `EntryCommitment_i` is not complete within `n` times this after the request               | 20 s                             |
| Deposit deadline         | terminate (`DepositNotReceived`) if `SSA_i` is not funded within `n` times this after `B` derived it   | 60 s                             |
| Recovery idle            | terminate if a funded SSA receives no share for this long while `B` serves packets; re-armed otherwise | 60 s                             |
| Share silence            | where `B` sends fill: terminate if the funded front SSA receives no share for this long                | 360 s                            |
| Recovery hard limit      | terminate if an SSA is not recovered within this after it became the front SSA                         | 4 h                              |
| Service before funding   | serve at most this many packets while the front SSA is not funded                                      | 0 packets                        |
| Egress credit            | while the front SSA is funded, serve it only within its credit (below)                                 | `S` = 2 048 packets              |
| Re-sends and re-requests | Sections 2.3.8 and 2.3.9                                                                               | 3 s; opening request: 2 re-sends |

- A recovered SSA stays the front SSA for these limits until a share of a later SSA arrives, all its `E` shares have arrived, or it has been served
  `E + S` packets.
- The credit of the funded front SSA: the packets served for it stay below `min(E, floor(h * (t+1+surplus) / (t+1)) + p) + S`, with
  `E = m * (t+1+surplus)` (Section 2.3.8).
- `h` counts the shares of the SSA that passed the checks of Section 2.3.5, at most `t+1+surplus` per polynomial.
- `p` counts the packets served for the SSA that may return none of its shares: those served before it was funded, and those on SURBs carrying an
  earlier SSA's shares; a packet of both kinds counts once. It is at most `p_max`, the service-before-funding limit. Other packets that return no
  share use up `S`.
- `B` thus serves an SSA at most `E + S` packets, those before its funding included, so without fill the last `p - S` shares of the SSA may never be
  returned.
- `A` SHOULD choose `surplus` so that an SSA still reaches its target recovery probability when, besides its share loss, its last `p_max - S` shares
  are not returned; any `surplus` does if `p_max <= S`, as with the RECOMMENDED `p_max = 0`. `B` does not check this; it accepts the advertised
  `surplus` (Section 2.3.7).
- `B` MAY terminate the Session when many SURBs without a share (Section 2.3.5) arrive while the front SSA is funded.

`A` SHOULD apply the 3 s repeat grace of Section 2.3.8 and MAY apply the retransmission limit of Section 2.3.9 (8 per SSA).

# 3 Security Considerations

- **Scope of the proof.** PIX proves that `B` handed reply packets to the first return-path relayer, not that `A` received them. End-to-end delivery
  would require an additional acknowledgement signed by `A`.
- **Group elements.** Every received group element MUST be checked to lie in the large order (sub)group before use (Section 2.3.1, steps 3d and 8b),
  as a small-order or invalid point can make verification unsound. Constant-term commitments and Exit commitments equal to the identity element MUST
  be rejected.
- **Commitment grinding.** Without `PoK_i` an Entry that saw `ExitCommitment_i` could pick commitments whose `SSA_i` key only it knows; a proof over
  the sum suffices, and `B`, which commits first, needs none.
- **Griefing by the Entry.** `A` can make `B` serve traffic it never pays for, by not allocating or by sending corrupt or too few shares. `B` bounds
  this with the limits of Section 2.3.12 and by terminating on the first failed check (Sections 2.3.5 and 2.3.6).
- **Out-of-order serving by the Entry.** An Entry that spread a batch's shares over all its SSAs could take up to `n` quotas of service and complete
  none. The emission order of Section 2.3.1 and the Exit's check of it bound this (Appendix 2).
- **Withholding by the Exit.** `B`'s own first return relayer can acknowledge a packet, which unlocks its share, and then drop it, so `A` cannot tell
  withheld packets from lost ones. The admission rule of Section 2.3.8 still admits every successor while `B` withholds up to about `L` of the packets
  it measures, plus the `4 * sigma` margin (about 50.6 % at the defaults, Appendix 4). An Entry that wants a tighter bound buys less `surplus`.
- **Price disagreement.** An allocation below the amount `B` requires is never treated as funded. `B` terminates, and since `A` does not know `b_i`,
  neither party can withdraw it. `A` MUST NOT allocate less than the agreed amount (Section 2.2).
- **Pool mismatch.** `B` never states which pool it serves a Session in (Section 2.2.1). If `B` ignored the pool id, `A` would allocate in a pool `B`
  does not watch: `B` terminates at the deposit deadline, and neither party can withdraw the allocation. The registry rule of Appendix 6 covers Exits
  that predate pool ids. Nothing in the protocol checks that both parties mean the same pool by an id: the registry binds an id to a deployment, and
  each party checks its own pool against it at startup (Appendix 6).
- **Resume takeover.** `B` authorises a resume by the pseudonym `P` alone (Section 2.3.10). A party that learns `P` can take over `A`'s funded PIX
  state at `B`. Binding a resume to a secret of the original Entry is not yet specified.
- **Anonymity.** `B` learns only `P`, `params`, the commitments and the shares. Unlinking payer and payee rests entirely on `W` (Section 2.2).

# 4 Update Log

- v0.7.0 (2026-12-15): Follows hoprnet master ef812ec919. Added batches, the 0.85 successor floor and the Entry's admission rule (Section 2.3.8),
  commitment retransmission (2.3.9), pseudonym continuity and resume (2.3.10), error codes (2.3.11) and timers (2.3.12). Shares of an SSA come before
  any share of a later SSA. Every failed share check, interpolation or `PoK_i` ends the Session; identity commitments are rejected; the return path
  needs at least one hop. `W` gains `DepositData` and `NotifyDeposit`. Defaults are now `m = 4096`, `t+1 = 32`, derived `surplus = 79`. The cost
  model, detection latency, commitment sizes and lifetimes moved to Appendix 4 (informative), and the full-matrix mode to Appendix 5 (informative).
  Appendix 3 now follows the HOPR Curvy pool. `U = 1452` is a constant of this protocol.
- v0.8.0 (2026-12-17): A Session names its deposit pool by a pool id (Section 2.2.1), assigned by the registry of Appendix 6; id 0 is the original
  pool, and an entry pins the pool's deployment per public network. An Exit refuses a pool it does not serve, and may serve several, each at its own
  price and quota range. hoprnet master 46909e5f7e implements pool 0 only: an Exit refuses every other id, and an Entry names none.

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
- `E/D` is the IETF ChaCha20 stream cipher [04], with a 96-bit nonce `iv`, a 256-bit key `k` and initial block counter 0.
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

Default `surplus`: the smallest value, at most 255, for which an SSA of `m` polynomials recovers with probability at least 0.99 when each share is
lost independently with probability 0.5:

```
F(s, l)  = P[ Binomial(t+1+s, 1-l) < t+1 ]        // one polynomial falls short
rec(s, l) = (1 - F(s, l))^m                       // every polynomial recovers
surplus  = min { s in 0..255 : rec(s, 0.5) >= 0.99 }, or 255 if none
```

With the defaults, one SSA covers `4096 * (32 + 79) = 454 656` packets, `454 656 * U` = 660 160 512 bytes ≈ 629.6 MiB (Section 2.3.7).

# Appendix 2

The HOPR PIX is instantiated in conjunction with the Start and Session protocol, as per RFC-0009 and RFC-0008:

- The Session ID is `A`'s 10-byte pseudonym `P` (RFC-0009). Those 10 bytes are the `P` input of `HS`, `KDF` and `PoK`.
- `ExitCommitmentRequest` is the RFC-0009 `SsaRequest`; `EntryCommitment_i_r` is `SsaCommit`; retransmission requests are `SsaRequest`s with missing
  runs. RFC-0009 defines the encodings.
- `Data_i` travels in `SsaRequest` as opaque bytes per SSA index.
- `A` advertises `params` (Section 2.3.2) in bits 127..96 of the `Additional Data` field of `StartSession` and sets the `UsePIX` capability bit
  (`0b0010_0000`). `B` echoes the same `params` in every `SsaRequest`.
- `A` names the pool (Section 2.2.1) by its id in bits 41..34 of the same field; zero bits name pool 0. The pool id is not echoed (RFC-0009 Section
  4.3.3).
- The price is a per-byte price times `Q`, computed by each side; it is not on the wire.

The HOPR instantiation makes these choices, in the terms of Section 2.3:

- **Constant terms only.** A share that fails to interpolate is the Entry's fault, since a SURB garbled in transit loses its share (RFC-0004,
  RFC-0005); fault isolation is therefore not needed.
- **Failure tolerance: zero.** The Exit terminates the Session on the first failed check (Sections 2.3.5 and 2.3.6).
- **Batches.** `n <= 2`: the Entry refuses a larger batch. The Exit uses the smallest `n` with `n * Q` inside its quota range.
- **Early recovery threshold.** The Exit requests the next batch once 85 % of the polynomials of the last SSA of the current batch are recovered (the
  floor of Section 2.3.8; an operator MAY raise it).
- **Tolerated share loss `L`** (Section 2.3.8): the largest `l` with `rec(surplus, l) >= 0.99` (Appendix 1), found by bisection to 2^-60.
- **Out-of-order check.** The Exit terminates the Session (`Unknown`) when more than 25 % of the useful shares received since the front SSA took the
  front belong to other SSAs, judged once at least 16 384 useful shares have arrived.

# Appendix 3

The privacy pool `W` (Section 2.2) MAY be realised by the Curvy shielded pool, with `C` = BabyJubJub (Appendix 1). This appendix describes the HOPR
Curvy pool. The zero-knowledge circuits and the note hash are part of Curvy and are not verified here.

| `W` operation   | Curvy realisation                                                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Deposit`       | `A` shields tokens (wxHOPR on Gnosis) from its Safe into the pool, as funding notes owned by `A`'s pool identity.                                                                    |
| `DepositData`   | `B` mints a scan identity `(K, V)` per `(P, i)`: `K` a compressed secp256k1 point (33 bytes), `V` a compressed BN254 G1 point (32 bytes). `Data_i` is `K` followed by `V`, 65 bytes. |
| `Allocate`      | `A` spends funding notes in a zero-knowledge proof and creates a note owned by `SSA_i` (the BabyJubJub point), sealed for `(K, V)`.                                                  |
| `NotifyDeposit` | `B` finds the note with its view secret. A note counts once it is committed to the notes tree and final; the notes of `SSA_i` add up.                                                |
| `Withdraw`      | `B` proves knowledge of `SSA_Priv_i` in a zero-knowledge proof and sends all notes of `SSA_i` to an Ethereum address.                                                                |

- On chain a note shows its id, the encrypted amount and token, an ephemeral key and a view tag; a spend publishes the `nullifier` of each note. The
  note id binds the owner to a per-note shared secret.
- Proofs are made by the pool client. A relayer MAY submit them, so the node does not appear as a transaction sender; a shield from the Safe is a
  public transaction.
- `B` keeps the view secret of `(K, V)` until it has withdrawn. The scan identity lets `B` find a note before it holds `SSA_Priv_i`; only `SSA_Priv_i`
  can spend it.
- `A` allocates once per `(P, i)`. `B` sums every note of `SSA_i` and withdraws them together; a note arriving after the withdrawal is lost.
- The funds always leave the pool to an Ethereum address (HOPR: the node's Safe); they are not moved to another note. Several SSAs are withdrawn in
  separate transactions.
- Curvy requires BabyJubJub; secp256k1 is too costly inside its proofs. The secp256k1 instantiation has no anonymous pool in HOPR.

# Appendix 4 (informative)

**Cost of the `m` / `t+1` split:**

- commitment transfer, storage and ingest are `m` group elements;
- validity checking is one scalar multiplication per polynomial, `m` in total;
- interpolation is `O(t^2)` field operations per polynomial, `m * (t+1) * t` in total, far cheaper than group operations;
- a faulty share is detected after `t+1` shares of its polynomial.

**Worked example of `E_min`.** The HOPR Entry emits the shares of the front SSA round-robin, in index order, over a window of `W` polynomials, where
`W` is 512 or the number of polynomials of the front SSA with shares left, if fewer. It drops a polynomial after its `t+1+surplus`-th share. With
`N = ceil(0.85 * m)`, `W0 = min(512, m)`, `J = floor((N - 1) / W0) * W0` and `W1 = min(W0, m - J)`:

```
E_min = J * (t+1+surplus) + t * W1 + (N - J)
```

At the defaults: `N = 3482`, `J = 3072`, `W1 = 512`, so `E_min = 3072 * 111 + 31 * 512 + 410 = 357 274`.

**Figures at the HOPR defaults** (`m = 4096`, `t+1 = 32`, `surplus = 79`, BabyJubJub):

| Figure                                                            | Value                                      |
| ----------------------------------------------------------------- | ------------------------------------------ |
| Packets per SSA, `E`                                              | 454 656                                    |
| Quota `Q`                                                         | 660 160 512 bytes ≈ 629.6 MiB              |
| Exit quota range                                                  | `Q / 4 ..= Q`, ≈ 157.4 to 629.6 MiB        |
| Exit batch size `n`                                               | 1 (configurable up to 9; Entries accept 2) |
| Constant-term commitments per SSA                                 | 4096, ≈ 131 KB                             |
| Tolerated share loss `L`                                          | ≈ 0.503                                    |
| `E_min`                                                           | 357 274 shares (78.6 % of `E`)             |
| `R` for the first successor (`w = 1`)                             | 176 411 packets (38.8 % of `E`)            |
| Share of the measured packets the Exit can withhold (`1 - R / T`) | ≈ 50.6 %                                   |

**Detection latency.** A corrupt share is detected when its polynomial reaches `t+1` shares. Under the HOPR emission order that is at most
`(t+1) * 512 = 16 384` packets into the polynomial's window. A dishonest Entry can place the corrupt polynomial in the last window of an SSA; it has
then funded the SSA and forfeits it.

**Commitment lifetimes (HOPR).** The Exit discards an incomplete `EntryCommitment_i` after 2 minutes, and an SSA's reconstruction state after 30
minutes without an acknowledged share.

# Appendix 5 (informative)

**Full-matrix (Feldman) commitment mode.** OPTIONAL; not selectable on the wire and not implemented in the reference implementation. `params` cannot
announce it, so both parties would have to agree on it out of band. A full-matrix Exit departs from the Section 2.3.3 rule to ignore `r != 0`.

- `A` also commits to the other coefficients, `M_i_r_u = T_i_u_r * BP` for `r = 1..t+1`, and sends them as `EntryCommitment_i_r` messages with
  `r >= 1`, without `PoK_i`, after every `r = 0` message. It sends them a block of polynomials at a time, so polynomials become verifiable
  progressively; the block size SHOULD equal the number of commitments that fit in one message.
- After checks 1 to 6 of Section 2.3.5, `B` checks each share against its column:

  ```
  y * BP == M_i_0_u + x * M_i_1_u + x^2 * M_i_2_u + ... + x^t * M_i_t_u
  ```

  The check needs the whole column `u`; shares of an incomplete column MUST be retained until it completes. A failed share MUST NOT occupy a slot of
  its polynomial, so a surplus share can take its place. `B` MAY tolerate an implementation-chosen number of failures and MUST terminate beyond it.
- Only checked shares count toward `t+1`, and the opening of Section 2.3.6 is then implied and MAY be skipped.

| Mode          | Commitments | Share validity                              | A faulty share                                                            |
| ------------- | ----------- | ------------------------------------------- | ------------------------------------------------------------------------- |
| Full-matrix   | `m * (t+1)` | each share on arrival                       | rejected alone and replaced by a surplus share                            |
| Constant-term | `m`         | per polynomial, after interpolation (2.3.6) | detected only after `t+1` shares of its polynomial; cannot be singled out |

- Constant-term mode cuts the commitment transfer, storage and ingest by a factor of `t+1` and removes per-share group arithmetic.
- Both modes satisfy the goals of Section 1.3.
- Constant-term mode is RECOMMENDED where the Exit is the sole reconstructing party, as in this protocol; full-matrix mode is preferable where a share
  can be corrupted without the Entry being at fault.
- Costs in full-matrix mode: `m * (t+1)` commitments, invariant in the split; `O(t)` scalar multiplications per share. The split should keep `t` as
  small as the tolerance for lost and failed shares allows.
- At the HOPR defaults: 131 072 commitments per SSA, ≈ 4.2 MB.

# Appendix 6

The deposit pool registry of the HOPR network (Section 2.2.1):

| Pool id | Pool                                                                                                          |
| ------- | ------------------------------------------------------------------------------------------------------------- |
| 0       | The original pool, in which the network settled PIX before pool ids existed: the HOPR Curvy pool (Appendix 3) |
| 1..255  | Unassigned                                                                                                    |

The deployments of the assigned pools, per public HOPR network:

| Pool id | HOPR network               | Chain id     | Pool contract                                                 |
| ------- | -------------------------- | ------------ | ------------------------------------------------------------- |
| 0       | Piz Palu (`piz-palu-prod`) | 100 (Gnosis) | Curvy aggregator `0x3f2b578c6844b8d65b67dba4107db61d51b9020c` |

- An id is assigned by a change to this appendix and MUST NOT be reassigned.
- An entry gives the format of the pool's `Data_i` and, for every public HOPR network the pool runs on, its deployment: the chain id and the address
  of the pool's contract. For a Curvy pool that contract is the aggregator, from which the pool's other contracts follow.
- A party MUST verify at startup that the pool it runs under an id is the deployment this appendix lists for that id on its network, and MUST NOT use
  the id otherwise. A network this appendix does not list, such as a local or test network, is not pinned.
- An Exit that predates pool ids ignores the id `A` names and serves pool 0 (Section 3, pool mismatch). An id other than 0 MUST NOT be assigned while
  such Exits can still be reached.
