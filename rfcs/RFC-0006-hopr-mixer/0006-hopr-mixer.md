# RFC-0006: HOPR Mixer

- **RFC Number:** 0006
- **Title:** HOPR Mixer
- **Status:** Finalised
- **Author(s):** Tino Breddin (@tolbrino)
- **Created:** 2025-08-14
- **Updated:** 2026-12-25
- **Version:** v1.1.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)

## 1. Abstract

This RFC describes the HOPR mixer component, a critical element of the HOPR mixnet that introduces temporal mixing to break timing correlations
between incoming and outgoing packets. By applying random delays to packets, the mixer effectively destroys temporal patterns that could otherwise be
exploited for traffic analysis attacks. This specification details the mixer's design, implementation requirements, and integration points to enable
consistent implementations across different HOPR nodes whilst balancing anonymity protection against latency and throughput requirements.

## 2. Motivation

In mixnets, simply forwarding packets through multiple hops is insufficient to prevent traffic analysis attacks. Even with encrypted packet contents
and obscured routing paths, adversaries can correlate packets by observing timing patterns. An observer monitoring network traffic at multiple points
can potentially link incoming and outgoing packets based on their arrival and departure times. This technique is known as timing correlation or an
intersection attack.

Without temporal mixing, an adversary who observes a packet arriving at node A at time `t₁` and a packet leaving node A at time `t₂ ≈ t₁` can infer
with high probability that these packets are the same, thus tracking packets through the network and potentially deanonymising communications.

The HOPR mixer addresses this attack vector by:

- **breaking temporal correlations**: introducing random delays between packet arrival and departure times, making timing-based correlation
  significantly more difficult
- **configurable privacy-latency trade-offs**: providing tunable delay parameters to balance anonymity protection against performance requirements
- **efficient implementation**: using a bounded, time-ordered buffer whose insertion and release operations stay cheap under load
- **high-throughput support**: maintaining mixing effectiveness even under high packet rates

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series.

Additional mixer-specific terms include:

_mixing delay_: A random time interval added to a packet's transit time through a node to prevent timing correlation attacks.

_release timestamp_: The calculated time at which a delayed packet should be forwarded from the mixer.

_mixing buffer_: The bounded buffer that holds delayed packets until their release.

_delay engine_: The rule that assigns each packet its delay and decides when it leaves the mixing buffer. This RFC specifies two: the uniform engine
(§4.3.2) and the Poisson engine (§4.3.3).

## 4. Specification

### 4.1. Overview

The HOPR mixer follows a flow-based design that is split into these steps:

1. Accept packets from upstream components
2. Assign random delays to each packet
3. Store packets in a time-ordered buffer
4. Release packets when their delay expires

### 4.2. Configuration Parameters

A mixer is configured with a buffer capacity and one delay engine with its parameters. An implementation MUST implement at least one of the two
engines specified in §4.3 and MUST apply exactly one engine to all packets of a mixer instance.

| Parameter          | Engine  | Default | Meaning                                                                                 |
| ------------------ | ------- | ------- | --------------------------------------------------------------------------------------- |
| `capacity`         | both    | 20,000  | Maximum number of packets in the mixing buffer (§5.2)                                   |
| `min_delay`        | uniform | 0 ms    | Lower bound of the delay interval                                                       |
| `delay_range`      | uniform | 20 ms   | Width of the delay interval; the maximum delay is `min_delay + delay_range`             |
| `max_delay`        | Poisson | 20 ms   | Bound on when every packet falls due (§4.3.3); `0` disables mixing                      |
| `miss_probability` | Poisson | 0.01    | Shape of the truncated exponential delay, in the open interval `(0, 0.5)`               |
| `target_occupancy` | Poisson | 0       | Buffer occupancy the Poisson engine aims for; `0` selects bounded-latency mode (§4.3.3) |

The default engine depends on the component:

- The reference mixer library (`hopr-transport-mixer`) defaults to the Poisson engine with the defaults above.
- The reference node (`hoprd`) selects the uniform engine with `min_delay = 0 ms` and `delay_range = 20 ms`. It does so also when its configuration
  file names no engine, and it exposes only the uniform parameters.

The delay engine is local to a node. Nodes with different engines or parameters interoperate without restriction.

### 4.3. Core Components

#### 4.3.1. Delay Assignment

When a packet arrives at the mixer, the delay engine draws its random delay (or, for the Poisson engine, its release tag) once, and the packet is
inserted into the mixing buffer with it. No further randomness is drawn for the packet until it is released.

To generate a satisfactory random delay, the following conditions MUST be met by both engines:

- MUST use a CSPRNG with sufficient entropy (at least 128 bits of entropy)
- MUST generate independent delays per packet, with no correlation or reuse across packets
- MUST NOT leak information about delay values through timing side channels

The two engines trade simplicity against anonymity. The uniform engine is a simple baseline that is easy to implement and analyse. The Poisson engine
draws exponentially distributed delays, as in Loopix [02], which makes packet timings harder to link. It truncates the distribution so that every
packet falls due within `max_delay`; the truncated delays are therefore not memoryless.

#### 4.3.2. Uniform engine

The uniform engine draws each packet's delay uniformly from the half-open interval `[min_delay, min_delay + delay_range)`. The reference
implementation draws whole milliseconds, so the largest delay it assigns is `min_delay + delay_range − 1 ms`. The release timestamp is
`current_time + delay`, taken from a monotonic clock.

The interval is empty when `delay_range` is zero, so `delay_range` MUST be greater than zero unless `min_delay` is zero too (§4.5.1). An
implementation MUST reject `min_delay > 0` with `delay_range = 0` at configuration time; a fixed, non-zero delay is not supported.

The uniform engine keeps packets in a mixing buffer where:

- Packets are ordered by their release timestamps
- The packet with the earliest release time is always at the top
- Insertion and extraction operations have `O(log n)` complexity
- If multiple packets share the same `release_time`, the ordering MUST be stable FIFO by insertion sequence

This ensures efficient processing even under high-load conditions.

#### 4.3.3. Poisson engine

The Poisson engine releases packets against a virtual clock instead of per-packet wall-clock deadlines. It derives two constants from its parameters:

```text
g_max  = ln(1 / miss_probability)
mu_max = max_delay / g_max
```

The engine keeps a dimensionless virtual time `V`. On every arrival and on every release check at wall-clock time `t`, `V` advances by
`(t − t_last) / mu_max`, where `t_last` is the time of the previous advance. When `target_occupancy > 0`, each accepted arrival also advances `V` by
`1 / target_occupancy`.

When a packet is accepted, the engine advances `V` and draws `g` from the exponential distribution with mean 1, truncated to `[0, g_max)`, by inverse
transform: `g = −ln(1 − u · (1 − e^(−g_max)))` with `u` uniform in `[0, 1)`. The packet's release tag is `V + g`. The packet is released once `V`
reaches its tag.

This gives the engine the following properties:

- **Hard bound**: `V` advances by at least `(t − t_last) / mu_max`, so every packet is due within `mu_max · g_max = max_delay` of its arrival, under
  any load. A packet released later than that was held up by a late release check, not by its tag.
- **Catch-up**: a late release check advances `V` further and releases more packets at once.
- **Bounded-latency mode** (`target_occupancy = 0`, the default): each delay is `mu_max · g`, a truncated exponential delay whose distribution does
  not depend on load. Its mean is `mu_max · (1 − miss_probability · g_max / (1 − miss_probability))`, about 4.14 ms at the defaults.
- **Constant-privacy mode** (`target_occupancy > 0`): arrivals advance the clock as well, so under high load the buffer occupancy stays near
  `target_occupancy` and the delays shrink. Under low load the delays grow towards, but never past, `max_delay`.

On each release check the engine releases every packet whose tag is due and MUST emit the released packets in a uniformly random order. When the
buffer becomes empty, `V` MAY be reset to zero. When `max_delay = 0`, the engine applies no delay and releases packets in arrival order.

The reference implementation keeps the buffer as an unordered list and scans it on each release check. It wakes at the earliest pending tag, no sooner
than 100 µs after the previous check, and at least every 200 ms while the buffer is empty.

### 4.4. Operational Behaviour

#### 4.4.1. Packet processing flow

With the uniform engine, packet processing SHOULD use the following flow:

```
1. Packet arrives at mixer via sender
2. Random delay is generated: delay ∈ [min_delay, min_delay + delay_range)
3. Release timestamp calculated: release_time = now() + delay
4. Packet wrapped with timestamp and inserted into buffer
5. Receiver woken if sleeping
5a. If the inserted packet has an earlier `release_time` than the current head, re-arm the timer to the new head
6. When current_time ≥ release_time, packet is released to Receiver
6a. Upon wake (including after system sleep), release all packets with `release_time` ≤ current_time before sleeping again
```

With the Poisson engine, an arriving packet gets its release tag (§4.3.3) and is added to the buffer; on each wake the engine advances `V`, releases
every due packet in random order, and sleeps until the earliest remaining tag falls due.

#### 4.4.2. Timer Management

The mixer requires a timer that is able to:

- Wake the mixer at the next packet's `release_time` (uniform engine) or when the earliest release tag falls due (Poisson engine)
- Use minimal system calls and context switches
- Handle concurrent access safely
- Use a monotonic clock source (not wall clock) for computing `release_time`
- Handle system sleep/clock adjustments by releasing all overdue packets immediately upon wake

NOTE: The need for a dedicated timer MAY be satisfied automatically when using an RTOS and its native waking mechanisms.

### 4.5. Special Cases

#### 4.5.1. Zero Delay Configuration

When both `min_delay` and `delay_range` are zero (uniform engine), or `max_delay` is zero (Poisson engine):

- Packets pass through without mixing
- Original packet order is preserved
- Useful for testing or non-anonymous operation modes

## 5. Design Considerations

### 5.1. Performance Optimisation

An implementation should prioritise:

- **minimal allocations**: Pre-allocated buffer reduces memory pressure
- **efficient data structures**: Binary heap provides `O(log n)` operations
- **lock minimisation**: Fine-grained locking for concurrent access
- **timer efficiency**: Single shared timer reduces system overhead, including minimising runtime system overhead by using a single thread

### 5.2. Abuse Resistance and Resource Limits

- **timing attacks**: Random delays must use cryptographically secure randomness
- **statistical analysis**: The uniform engine is a simple baseline; the Poisson engine's exponential delays, as in Loopix [02], give better
  resistance to pattern inference
- **queue bounds and DoS**: The mixer MUST use a bounded buffer with backpressure. Implementations MUST define behaviour when full (e.g., drop-tail
  oldest/newest, randomised drop, or reject upstream sends) and expose metrics/alerts to prevent memory exhaustion attacks. In the reference
  implementation both engines count buffered packets plus slots promised to waiting senders against `capacity`. A sender that waits for readiness is
  suspended until a slot frees; a send that does not wait is rejected with a "full" error, and a rejected packet does not affect the delays of the
  buffered ones.

### 5.3. Monitoring and Metrics

The mixer should track:

- Current queue size
- Average packet delay (the reference implementation averages over `5 × d` packets, where `d` is the engine's maximum delay in milliseconds:
  `min_delay + delay_range` or `max_delay`)

These metrics aid in:

- Performance tuning
- Detecting abnormal traffic patterns
- Capacity planning

## 6. Security Considerations

### 6.1. Threat Model

The mixer defends against:

- **timing correlation attacks**: Randomised delays make linking input/output packets by timing significantly harder
- **statistical traffic analysis**: Random delays reduce pattern predictability but do not eliminate all analysis
- **queue manipulation**: Authenticated packet handling prevents injection attacks

### 6.2. Limitations

The mixer does not protect against:

- **Low-volume spread traffic** that does not produce a sufficient number of messages to be mixed within the delay window
- **Global passive adversaries** with unlimited observation capability
- **active attacks**: packet dropping or delaying by malicious nodes
- **side channels**: CPU, memory, or network-level information leaks

## 7. Drawbacks

- **increased latency**: Every packet experiences additional delay
- **memory usage**: Buffering packets requires memory proportional to traffic volume and queue size
- **complexity**: Adds another component to the protocol stack, which even makes node-local debugging harder
- **simplistic nature**: The uniform engine, and the Poisson engine in bounded-latency mode, do not account for the number of packets in the buffer.
  With more packets in the mixer, the delay could decrease without weakening the mixing. Only the Poisson engine's constant-privacy mode (§4.3.3)
  adapts to load.

## 8. Alternatives

Alternative mixing strategies considered:

- **batch mixing**: Release packets in fixed-size batches (higher latency)
- **threshold mixing**: Release when buffer reaches a certain size (variable latency)
- **stop-and-go mixing**: Fixed delays at each hop (predictable patterns)

Both engines of this RFC are continuous mixing: every packet gets its own delay, and no packet waits for a batch or a threshold. The Poisson engine
(§4.3.3) follows Loopix [02] in drawing exponential delays, but it truncates them at `max_delay` and does not tie them to cover traffic.

## 9. Unresolved Questions

- Optimal delay parameters for different network conditions
- Adaptive delay strategies based on traffic patterns
- Integration with node-local cover traffic generation
- Memory usage limits and robust overflow handling strategies

## 10. Future Work

- **cover traffic coupling**: Combine the Poisson engine with node-local cover traffic, as in Loopix [02], so that real packets are harder to
  distinguish from cover packets
- Performance optimisations for hardware acceleration

## 11. Update Log

- v1.1.0 (2026-12-25): Follows hoprnet `d83aa28`. The uniform engine's default `delay_range` is 20 ms (was 200 ms) and its interval is half-open.
  Added the Poisson engine (§4.3.3), the default of the reference mixer library; `hoprd` selects the uniform engine. Added the `capacity` parameter
  (20,000) and the reference full-buffer behaviour. A zero `delay_range` with a non-zero `min_delay` is invalid (it used to mean a fixed delay).
- v1.0.1 (2026-06-19): Corrected spelling to use British English.

## 12. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). _IETF RFC 2119_.

[02] Piotrowska, A. M., Hayes, J., Elahi, T., Meiser, S., & Danezis, G. (2017). [The Loopix Anonymity System](https://arxiv.org/pdf/1703.00536.pdf).
_26th USENIX Security Symposium_, 1199-1216.
