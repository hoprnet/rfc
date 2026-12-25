# RFC-0014: Path-finding

- **RFC Number:** 0014
- **Title:** Path-finding
- **Status:** Finalised
- **Author(s):** Tibor Csóka (@Teebor-Choka)
- **Created:** 2026-06-05
- **Updated:** 2026-12-25
- **Version:** v1.2.0 (Finalised)
- **Supersedes:** none
- **Related Links:** [RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md),
  [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md), [RFC-0005](../RFC-0005-proof-of-relay/0005-proof-of-relay.md),
  [RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md), [RFC-0008](../RFC-0008-session-protocol/0008-session-protocol.md),
  [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md),
  [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md)

## 1. Abstract

This RFC specifies the multi-hop path-finding mechanism for the HOPR protocol. Given a directed channel graph whose edges carry quality observations
produced by the probing mechanism defined in [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md), a path-finding node
enumerates simple paths of a requested length, scores each candidate from its per-edge quality values, prunes the pool for consistency and relay
diversity, validates every candidate against on-chain channel state, and selects one path by weighted-random sampling. Accepted candidates are cached
with periodic background refresh to amortise discovery cost.

## 2. Motivation

[RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md) defines how the local node collects telemetry about its
neighbourhood and populates a directed channel graph with per-edge quality observations. That RFC explicitly leaves path selection out of scope. This
document closes that gap.

Path selection in an anonymous mixnet cannot rely on shortest-path or least-latency heuristics alone. Three competing requirements shape the design:

1. **Anonymity**: Deterministic best-path selection would allow a passive adversary to predict which relay nodes will carry a given flow, breaking
   sender anonymity. Path selection MUST introduce randomness.

2. **Reliability**: Paths that traverse low-quality or disconnected edges increase packet loss. Candidates with very low quality MUST be down-weighted
   or pruned so that the sender is unlikely to select them.

3. **Incentivisation**: Every hop except the last MUST be backed by an open payment channel, ensuring relay nodes receive economic compensation for
   forwarding.

These requirements motivate a quality-weighted random selection over a candidate pool of validated simple paths, as specified in §4.

## 3. Terminology

The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are
to be interpreted as described in [01] when, and only when, they appear in all capitals, as shown here.

All terminology used in this document, including general mix network concepts and HOPR-specific definitions, is provided in
[RFC-0002](../RFC-0002-mixnet-keywords/0002-mixnet-keywords.md). That document serves as the authoritative reference for the terminology and
conventions adopted across the HOPR RFC series.

The following additional terms are defined for use within this document:

**Channel graph**: The directed graph maintained by each node whose vertices are HOPR nodes (identified by their off-chain public key) and whose
directed edges represent physical or logical connections, each carrying quality observations as defined in
[RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md) §4.2.

**Edge score**: A real number in `[0, 1]` derived from the probe observations on a directed edge. An edge with a score of `0` is unusable for path
selection; a score of `1` represents optimal quality. The formula is defined in §4.2.

**Path value**: The multiplicative product of edge scores along a candidate path, in `[0, 1]`. A zero path value means the path is unusable.

**Candidate pool**: The set of simple paths of a requested length enumerated from the channel graph, each paired with its path value. Candidates with
a zero or negative path value are discarded before further processing.

**Validated path**: A candidate path that has been confirmed against the on-chain channel resolver — every consecutive pair of nodes is backed by an
open payment channel, and every node identity resolves correctly on-chain.

**Path planner**: The component that owns the cache of validated paths, drives the selector, and resolves incoming routing requests into a concrete
`ValidatedPath`.

**Path selector**: The stateless component that performs graph traversal and returns a candidate pool for a given `(source, destination, hops)` query.

**Hop count** (`hops`): The number of intermediate relay nodes on a path (excluding source and destination). A path with `hops = 1` traverses a single
relay between sender and receiver.

## 4. Specification

### 4.1 Network graph inputs

Path-finding operates over the channel graph described in [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md) §4.2. This
section summarises the properties consumed by path-finding; the full graph construction and probing protocol are defined in
[RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md) and are out of scope here.

Each directed edge `(u → v)` in the graph stores an observation record with up to two independent measurement streams:

- **Immediate observations** (from immediate-neighbour probes, RFC-0010 §4.2.1.1): round-trip latency samples and connectivity status for the direct
  `u → v` link.
- **Intermediate observations** (from loopback path probes, RFC-0010 §4.2.1.2): attributed latency for the `u → v` segment within a longer path, the
  on-chain channel balance available to fund tickets, and a real-traffic delivery signal derived from completed SURB round trips (RFC-0010 §4.2).

Each measurement stream keeps an exponential moving average (EMA) of probe success (window depth `N = 5`). The immediate stream keeps an EMA of its
latency samples (window depth `N = 3`). The intermediate stream instead keeps the latency samples attributed to the edge in a sliding window of the
last `intermediate_latency_window` samples (default `5`, at most `32`) and uses their minimum (§4.2). In the reference implementation the EMA depths
are fixed constants.

The intermediate stream also records whether the relay at the end of the edge delivers (RFC-0010 §4.2.5):

- the SURB delivery rate, read relative to the edge's own decaying peak and discounted by its recent trend; and
- the share of loopback probes over the edge that returned within the loopback window (default 60 s).

The relay is **starved** when this evidence reads exactly zero: every witness present is negative. The SURB witness is negative when no SURB came
back. The loopback witness is negative when no loopback returned, except that once at least `min_loopbacks_for_rate` loopbacks (default `3`) crossed
the edge in the window, it is negative unless at least `min_loopback_return_rate` of them (default `0.1`) returned. For example, one returned loopback
out of 11 with no SURB back starves the relay.

### 4.2 Edge score

The edge score for a directed edge `(u → v)` is derived from the probe observation record as follows.

**Latency score** — a latency `ms` in milliseconds maps to a multiplier in `(0, 1]` by a continuous, strictly decreasing curve:

```text
latency_score(ms) = half_score_ms / (half_score_ms + ms)
```

with `half_score_ms = 100` by default, so `latency_score` is `1.0` at 0 ms, `0.5` at 100 ms and `0.2` at 400 ms. When a stream has delivery evidence
but no latency to score, the multiplier is `unmeasured_latency_score` (default `0.5`, the score of a 100 ms link), so at an equal rate any link
measured faster than 100 ms outranks one whose latency is unknown. The form `half_score_ms / (half_score_ms + ms)` is used rather than
`1 / (1 + ms / half_score_ms)`, which overflows to `0` for a very small `half_score_ms`.

**Immediate link score**:

```text
imm_score = probe_success_rate × latency_score(latency EMA)
```

It is absent until the immediate stream has recorded a probe outcome. While the relay at the end of the edge is starved (§4.1), `imm_score = 0`: a
neighbour that answers pings but drops what it should relay must not keep a good score.

**Intermediate link score**:

```text
inter_score = delivery_rate × latency_score(latency)
```

- `delivery_rate` is the SURB delivery rate when SURB traffic crossed the edge in the window, else the loopback probe success EMA. While the edge's
  own loopbacks keep returning, the larger of the two is used instead, because SURBs that are minted but not yet spent read the same as lost ones.
  This exception ends when the run of loopbacks lost since the last returned one has a probability below `0.05` at the edge's return rate, or when the
  SURB rate has collapsed and no loopback has returned since.
- `latency` is the minimum of the sliding window of attributed latency samples (§4.1). The minimum reduces the influence of the random mixing delays
  that relays add ([RFC-0006](../RFC-0006-hopr-mixer/0006-hopr-mixer.md)), which only ever lengthen a sample. When the window is empty, the immediate
  stream's latency EMA is used, and when that is absent too, the `unmeasured_latency_score` multiplier applies.
- `inter_score` is absent until there is a `delivery_rate`.

**Combined edge score** — the edge score combines the two measurement streams:

```text
edge_score =
  0                                if the relay is starved (§4.1)
  (imm_score + inter_score) / 2   if both streams are present
  inter_score                      if only intermediate is present
  imm_score                        if only immediate is present
  none (unusable)                  if neither stream is present
```

An edge with no observations at all yields no score and MUST be treated as unusable. A stream counts as present only when it carries at least one
probe or delivery observation; recording channel balance or connectivity alone does not make a stream contribute to the score. A starved relay scores
`0` outright, so a healthy ping on the immediate stream cannot average it up to one half.

The curve parameters `half_score_ms`, `unmeasured_latency_score` and `intermediate_latency_window` are configuration of the channel graph (§4.7).
`half_score_ms` MUST be finite and greater than `0`, `unmeasured_latency_score` MUST be in `[0, 1]`, and `intermediate_latency_window` MUST be in
`1..=32`.

### 4.3 Path-value function

Path-finding uses three variants of an edge value function, supplied as an opaque parameter to the graph traversal algorithm. Each variant enforces a
set of edge admission criteria and computes a per-edge cost in `(0, 1]` for admissible edges, or a non-positive sentinel for inadmissible ones. The
traversal algorithm prunes any path containing a non-positive edge cost.

The three variants are:

**`forward(length, edge_penalty, min_ack_rate, ticket_face_value)`** — used for forward paths (`source = local node`). Applied to every edge in the
path.

**`forward_without_self_loopback(length, edge_penalty, min_ack_rate, ticket_face_value)`** — used in Phase-2 extended forward search (§4.4.1). Applied
to every edge except the appended final hop.

**`returning(length, edge_penalty, min_ack_rate, ticket_face_value)`** — used for return paths (`source ≠ local node`). Applied to every edge in the
path.

`ticket_face_value` is the network-wide, time-varying single-hop ticket price; it is resolved once per query from the graph and defaults to `1` when
unknown. It lets the funding check below express channel capacity in units of the tickets a hop must actually issue.

The admission and cost rules applied by the variants are:

1. **Last-edge connectivity**: connectivity gating differs by variant. For `returning`, the last edge (relay → local node) MUST carry an immediate
   stream and MUST NOT be observed as disconnected — an edge without an immediate stream, or whose connectivity is observed to be `false`, is pruned,
   while an immediate stream of unknown connectivity is admitted. It is scored by `imm_score`. For `forward`, the last edge is never pruned on
   connectivity grounds: it is scored from the intermediate channel balance if one is present, else from immediate connectivity, and otherwise falls
   through to the unprobed-edge penalty (rule 4). This reflects that a forward path's final hop to a pure end-user need carry neither an open channel
   nor a probe.

2. **Intermediate-edge funding**: every edge that is not the last MUST be backed by a channel whose on-chain balance can fund the tickets the relay
   will still have to issue. Concretely, the edge is admitted only when `balance ≥ remaining_hops × ticket_face_value`, where `remaining_hops` is the
   number of edges after it. This is the bare requirement with no safety margin; any margin above it is the funding strategy's concern. A channel that
   is open but drained (`balance = 0`) fails this test and is pruned, as does an edge with no known balance. When `ticket_face_value` is zero (free
   relaying) any known balance, zero included, suffices, because a zero-value ticket still needs a channel to be issued on. An admitted edge is scored
   by `inter_score`, or the `edge_penalty` when that is absent.

3. **Acknowledgement rate**: applied to the local node's own hop: the first edge of `forward` and `forward_without_self_loopback`, the last edge of
   `returning`, and the single edge of a direct (`length = 1`) forward path. An edge whose acknowledgement rate is below `min_ack_rate` receives a
   non-positive cost and is pruned; an edge at or above it has its cost multiplied by the acknowledgement rate; an edge with no acknowledgement
   observation has its cost multiplied by `edge_penalty`. The `min_ack_rate` parameter MUST be in `[0, 1]`.

4. **Unprobed-edge penalty**: an edge that lacks probe observations is assigned a cost of `edge_penalty` (default `0.5`) rather than `0`. This allows
   unprobed edges to be selected but makes them less likely than well-observed edges. The `edge_penalty` parameter MUST be in `[0, 1]`; a value of `0`
   is raised to the floor of rule 5.

5. **Measured-dead floor**: an edge whose score is measured to be exactly `0`, and an edge charged an `edge_penalty` of `0`, is floored to
   `MEASURED_DEAD_FLOOR = 1e-9` rather than pruned. This keeps a demonstrably-dead edge in the candidate space with negligible selection probability
   so that the probing subsystem continues to observe it and can detect recovery (RFC-0010 §4.2.3); pruning it outright would stop it from ever being
   probed again. Routing traversal additionally leaves out every edge whose relay is starved (§4.1, §4.4), while probe traversal still walks it.

6. **Relay health**: an implementation MAY keep a health value in `[0, 1]` for each relay, judged from its own local evidence. Every edge that leads
   into a relay — every edge but the last for `forward` and `returning`, and every edge for `forward_without_self_loopback` — has its cost multiplied
   by the health of the node it leads to. A health of `0` rejects the edge. A relay with no health value has not been judged and its edges are not
   scaled. The reference implementation derives health from SURB reply races (which relay's replies come home late) and publishes a relay it has
   judged dead at health `0`, then at `10⁻⁶` while it is on probation; the judging mechanism is not specified here.

7. **Path value accumulation**: the path value is the product of all per-edge costs along the path:

```text
path_value = ∏ edge_cost(e)   for each edge e in path
```

Because all costs are in `(0, 1]`, the path value decreases monotonically with path length and with the number of low-quality edges.

The first edge of a forward path (the local node's outgoing hop, in `forward` and `forward_without_self_loopback`) MUST carry an immediate stream that
is not observed as disconnected and MUST pass the funding condition of rule 2. It is scored by the combined edge score of §4.2 rather than by a single
measurement stream. The first edge of a return path (destination → relay) is an ordinary funded edge under rule 2.

### 4.4 Candidate generation

The path selector enumerates simple paths through the channel graph using bounded depth-first search (DFS). The algorithm tracks a visited-node set to
prevent cycles; all returned paths are acyclic (no node is visited twice).

At each node the DFS visits the outgoing edges in a random order. For routing, the order is a weighted random permutation without replacement [03]
with weight `max(s × h, 10⁻³)²`, where `s` is the edge score of §4.2 (or `edge_penalty` without one) and `h` is the relay health of §4.3 rule 6 (or
`1`). Better edges are thus explored first, so a capped search finds good paths sooner, while every edge keeps a chance. Routing traversal skips every
edge whose relay is starved (§4.1). Probe traversal (RFC-0010) uses a uniform random order and still walks starved edges, because a returning probe is
the only way such an edge can be seen to recover.

The hop bound is `MAX_INTERMEDIATE_HOPS`, which limits the maximum path length to `MAX_INTERMEDIATE_HOPS + 1` directed edges. This limit is enforced
by the path identifier encoding, which reserves space for exactly five node slots.

Candidate enumeration is capped at `max_paths` (default `50`) paths per query to bound the cost of the DFS.

**Spread over first relays**: a single capped DFS returns the whole subtree of one first relay before it reaches the next, so a pool of 50 can name
only one or two first relays. For paths of two or more edges the selector therefore first enumerates the admissible first edges, then searches each
first relay's continuations separately for an even share `⌈max_paths / first_relays⌉`, continuing the path value from the value after the first edge
so that every path costs exactly what one traversal would make it cost. The shares are interleaved, so a pool cut short at `max_paths` keeps as many
first relays as the cap permits. A continuation that has no positive value or runs back through the source does not count towards the share; while too
few usable continuations are found, the search for that relay is repeated with a doubled limit, at most four times in total. Phase 1 (§4.4.1) and
return-path generation (§4.4.2) both use this spread search.

#### 4.4.1 Two-phase forward candidate generation

When the source of a path query is the local node (a forward path), candidate generation proceeds in two phases:

```mermaid
flowchart TD
    A[Query: source=me, dest, hops] --> B["Phase 1: simple_paths(me, dest, hops+1)\nEdgeValueFn::forward"]
    B --> C{"|candidates| >= max_paths?"}
    C -- yes --> G[Return candidate pool]
    C -- no --> D["Phase 2: simple_paths_from(me, hops)\nEdgeValueFn::forward_without_self_loopback\nAppend dest to each result\nSkip if dest already in path\nSkip if already found in Phase 1"]
    D --> E[Merge Phase 1 + Phase 2 results]
    E --> G
```

_Fig. 1: Two-phase forward candidate generation_

**Phase 1** enumerates simple paths of exactly `hops + 1` edges from `source` to `dest` using `EdgeValueFn::forward`. Paths with a zero or negative
path value are discarded. Up to `max_paths` candidates are collected.

**Phase 2** is only triggered when Phase 1 produces fewer than `max_paths` candidates. It enumerates simple paths of exactly `hops` edges from
`source` to any reachable node using `EdgeValueFn::forward_without_self_loopback`, then appends `dest` to each result. The motivation is that the
final edge `(relay → dest)` may lack a payment channel (it is not required per RFC-0010 §4.2), so it would be pruned by Phase 1's capacity check.
Phase 2 allows that final hop to be appended with a neutral cost of `1.0`.

Before accepting a Phase-2 candidate, the selector MUST:

- discard any path where `dest` already appears as an intermediate node, as appending it would produce a node duplicate;
- discard any path whose appended final edge `(relay → dest)` is in the graph with a score of exactly `0`, which includes a starved one: that edge is
  measured dead, not missing; and
- discard any path already found in Phase 1 (matched by path content).

Phase 2 computes the cost of each edge against the length of the finished path (`hops + 1`), so the first edge's funding check covers the ticket for
the appended hop as well.

The remaining Phase-2 slots are filled up to `max_paths − |Phase 1 results|`.

#### 4.4.2 Return path candidate generation

When the source of a path query is a remote node (a return path), candidate generation uses a single phase: `simple_paths(source, dest, hops+1)` with
`EdgeValueFn::returning`. No Phase-2 extension is performed.

#### 4.4.3 Consistency pruning and relayer diversity

After candidate generation, the selector prunes the pool for consistency and relay diversity before it is handed to validation and weighting. Pruning
is governed by an anonymity floor `min_paths_anonymity_floor` (default `8`); setting the floor to `0` disables pruning.

When the pool is larger than the floor, the selector keeps exactly `min_paths_anonymity_floor` candidates. It:

1. prefers fully-measured candidates — those whose edges all carry latency observations (and, for multi-hop paths, channel balance) — over
   partially-observed ones, and fills any remaining places with partially-observed candidates in their enumeration order;
2. orders the fully-measured candidates by ascending total path latency; and
3. takes from them in four passes, each in latency order: first one candidate per not-yet-represented first relay whose later relays are all under the
   cap below; then any candidate under the cap; then, over the cap, candidates with a not-yet-represented first relay; then the best of the rest.

The cap expresses a preference on how often one relay appears past the first position: in at most `⌈n / 3⌉` of the `n` fully-measured candidates
retained, counting all later positions together. It is not a guarantee: passes three and four take candidates over the cap when too few remain under
it, so in a sparse graph one later relay can appear in every retained candidate. Without it the best path from each first relay often runs through the
same second relay, and the death of that one relay takes out the whole forward direction.

This bounds the pool to a diverse, well-measured set rather than many near-duplicate routes sharing a first or middle hop.

During traversal the selector folds per-path quality aggregates alongside the path value: total path latency, the minimum per-edge probe success rate,
the minimum per-edge acknowledgement rate, and a fundable-ticket floor (the minimum over edges of `balance / ticket_face_value`). The floor is unknown
while the ticket price is unknown. When the ticket price is zero, every edge counts as funding zero tickets, so every multi-hop path gets the same
minimum capacity factor in §4.5 and the factor does not change their relative weights. Total path latency adds each edge's latency, from its immediate
stream or else its intermediate stream, and is unknown as soon as one edge has neither. These aggregates feed the consistency pruning above and the
composite selection weight (§4.5).

### 4.5 Weighted random selection

The path planner holds a validated candidate pool as a `WeightedCollection<ValidatedPath>`. Each entry's weight is a **composite** of its path value
(§4.3) and two shaping factors derived from the per-path aggregates of §4.4.3:

```text
weight = path_value × latency_factor × capacity_factor
```

- `latency_factor = 1 / (1 + total_latency_ms / latency_halflife_ms)` — `1.0` at zero latency, `0.5` at `latency_halflife` (default `100 ms`), and
  neutral (`1.0`) when total latency is unknown.
- `capacity_factor = clamp(log10(max(fundable_tickets_floor, 1)) / log10(max(capacity_reference, 10)), 0.05, 1.0)` — a log-scaled preference for
  better-funded paths (`capacity_reference` default `10,000,000`), neutral (`1.0`) when the fundable-ticket floor is unknown and forced to `1.0` for
  zero-hop paths.

The collection stores each candidate's **tempered** weight, `weight^return_path_weight_temper` (default exponent `0.5`, MUST be in `(0, 1]`), for
forward and return paths alike (§4.5.1). Path selection draws one path by probability proportional to the stored weight. The selection algorithm is:

1. Compute `W = Σ weight_i` for all entries with `weight_i > 0`.
2. If `W ≤ 0`, return an error — no selectable path exists.
3. Draw a random sample `r ∈ [0, W)`.
4. Walk the collection in insertion order, accumulating `S += max(weight_i, 0)`.
5. Return the first entry where `S > r`.

A floating-point edge case (when `r` rounds to exactly `W`): return the last entry with a positive weight.

This scheme ensures that a path with twice the stored weight of another is selected with twice the probability, while all paths with positive weight
retain a non-zero selection chance. Paths with zero or negative weight MUST NOT be inserted into the collection.

**Random source**: every draw, forward and return, including the exploration decisions of §4.5.1, MUST use a cryptographically-secure random number
generator, because path selection is privacy-relevant.

#### 4.5.1 Tempering, exploration and plausibility

Forward and return draws use the same controls to keep relays diverse and continuously measured. The configuration names `return_path_weight_temper`
and `return_path_exploration` are kept for compatibility, although both apply to forward draws as well.

- **Tempering**: raising each weight to the power `return_path_weight_temper` flattens the distribution without changing the order of the candidates,
  so lower-weight paths are drawn more often than strict proportional sampling would allow. This bounds how much of a session rides on one relay. With
  weights `(0.4, 0.3, 0.2, 0.1)` and exponent `0.5`, the busiest relay's share falls from 40 % to 33 %.
- **Plausibility**: a candidate is **plausible** when its tempered weight is at least `0.1` times the best candidate's. A relay on probation or an
  edge measured dead (§4.3) makes a candidate implausible.
- **Exploration**: a fraction `return_path_exploration` (default `0.1`, MUST be in `[0, 1]`) of draws ignore the weights and pick uniformly among the
  plausible candidates, so that unfavoured paths keep receiving traffic and remain measured. `0` disables exploration.

**Forward draws** never take an implausible candidate: an ordinary forward draw sets the weights of implausible candidates to `0` before drawing, and
an exploring forward draw that lands on one is redrawn among the plausible ones. A forward packet through a dead or probationary relay is simply lost,
and it measures nothing. When the forward path starts at the local node, the reference implementation additionally removes candidates through a relay
it has judged to fail towards that Exit, unless that leaves no plausible candidate.

**Return draws** keep implausible candidates at their tempered weight in ordinary draws, because a reply through a relay on probation is what can
revive it. An exploring return draw may take an implausible candidate at most once per second per node; otherwise it is redrawn among the plausible
ones. The reference implementation draws each requested return path independently, so a relay MAY recur across the drawn set.

### 4.6 Path validation

Before a candidate path from the selector is stored in the cache, it MUST be validated against the on-chain channel state. Validation MUST check:

1. **Node resolution**: every `OffchainPublicKey` in the path MUST resolve to a chain account address via the local key store.
2. **Open payment channel**: every consecutive pair `(u, v)` in `[source] ++ path` MUST have an open payment channel from `u` to `v` in the on-chain
   channel registry. The only exception is the final hop `(relay → destination)`, consistent with RFC-0010 §4.2.
3. **No duplicate nodes**: the full node sequence (including source) MUST contain no repeated node.

Candidates that fail any validation check MUST be silently skipped (failure MAY be logged at debug level). If no candidate in the pool validates, the
planner MUST return a `PathNotFound` error for that `(source, destination, hops)` triple.

### 4.7 Cache and background refresh

The path planner maintains a cache of `WeightedCollection<ValidatedPath>` objects, keyed by `(source, destination, hops: u32)`, where source and
destination are the resolved off-chain public keys of the endpoints. Keying on the resolved key avoids storing the same route twice under its
chain-address and packet-key forms.

**Cache parameters** (SHOULD match implementation defaults):

| Parameter                    | Default    | Description                                                                                     |
| ---------------------------- | ---------- | ----------------------------------------------------------------------------------------------- |
| `max_cache_capacity`         | 10,000     | Maximum number of `(source, dest, hops)` entries                                                |
| `cache_ttl`                  | 10 s       | Time-to-live for each entry after insertion                                                     |
| `refresh_period`             | 5 s        | Period between background refresh sweeps                                                        |
| `max_cached_paths`           | 50         | Maximum candidates per cache entry (also the selector's `max_paths`)                            |
| `min_paths_anonymity_floor`  | 8          | Consistency-pruning floor (§4.4.3); `0` disables pruning                                        |
| `edge_penalty`               | 0.5        | Penalty multiplier for unprobed edges                                                           |
| `min_ack_rate`               | 0.1        | Minimum acknowledgement rate for edge admission                                                 |
| `latency_halflife`           | 100 ms     | Half-life of the latency weighting factor (§4.5)                                                |
| `capacity_reference`         | 10,000,000 | Reference fundable-ticket count for the capacity factor (§4.5)                                  |
| `return_path_weight_temper`  | 0.5        | Tempering exponent for forward and return draws (§4.5.1)                                        |
| `return_path_exploration`    | 0.1        | Fraction of uniform-random forward and return draws (§4.5.1)                                    |
| `max_plausible_loopback_rtt` | 30 s       | Upper bound on a plausible loopback round-trip, used to reject implausible latency attributions |
| `min_loopbacks_for_rate`     | 3          | Loopbacks in the window from which the return rate judges a relay (§4.1)                        |
| `min_loopback_return_rate`   | 0.1        | Return rate below which a relay with enough loopbacks is starved (§4.1)                         |

`refresh_period` MUST be at least 1 s and shorter than `cache_ttl`, and `max_cached_paths` MUST be at least 1.

**Channel graph parameters** (configuration of the graph that the planner reads; SHOULD match implementation defaults):

| Parameter                     | Default | Description                                                                         |
| ----------------------------- | ------- | ----------------------------------------------------------------------------------- |
| `half_score_ms`               | 100     | Latency in milliseconds at which the latency score of §4.2 is `0.5`                 |
| `unmeasured_latency_score`    | 0.5     | Latency multiplier for a stream with delivery evidence but no latency (§4.2)        |
| `intermediate_latency_window` | 5       | Samples in the intermediate stream's sliding-minimum latency window (§4.1, §4.2)    |
| `loopback_window`             | 60 s    | How long loopback outcomes over an edge are counted (§4.1); between 12 s and 1 hour |

The graph also takes `edge_penalty`, `min_ack_rate`, `max_plausible_loopback_rtt` and the starvation parameters `min_loopbacks_for_rate` and
`min_loopback_return_rate` from the planner configuration above, so that probing and routing judge edges alike.

**Cache miss behaviour**: when a routing request is not satisfied from cache, the planner MUST invoke the selector, validate all candidates, and
insert the resulting `WeightedCollection` before returning a selected path. Subsequent calls for the same key MUST be served from cache until the TTL
expires.

**Routing variants that bypass the cache**: explicit intermediate-path requests and zero-hop direct requests MUST bypass the cache entirely. These are
validated on every invocation.

**Background refresh**: the path planner SHOULD run a background task that periodically iterates all live cache keys and re-inserts a fresh
`WeightedCollection` for each key where the selector succeeds. This proactive sweep ensures that traffic bursts are served from cache rather than
triggering concurrent cache misses. The reference implementation also runs a sweep at once whenever relay health (§4.3) changes.

The background task MUST NOT block request handling. A key whose refresh finds no route (the selector returns no candidates or no candidate validates)
MUST be removed from the cache, provided the entry is still the one the refresh read when it began, because serving the old entry would keep drawing
paths through what made them fail, such as a dead relay. The next request for the key then fills it again. A refresh MUST NOT overwrite an entry that
was replaced while the refresh was running.

An implementation MAY also rebuild all entries for one source on demand, for example the return-path entries `(counterparty, local node, hops)` when
the counterparty's replies stop arriving. Such an on-demand rebuild replaces an entry only when it finds a route and otherwise keeps the existing
entry, because a live session draws its next return path from it.

### 4.8 Output

A successful path-planning operation produces a `ResolvedTransportRouting` comprising:

- A **forward path** (`ValidatedPath`) from the local node to the destination, selected per §4.5.
- Zero or more **return paths** (`ValidatedPath` each), from the destination back to the local node, used to construct SURBs for the reverse channel
  (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md) and
  [RFC-0009](../RFC-0009-session-start-protocol/0009-session-start-protocol.md)).
- A **pseudonym** (`HoprPseudonym`) identifying the session, generated randomly if not supplied by the caller.

Return paths use `RoutingOptions` from the forward request; they are sourced from `destination → local_node`, enumerated via return-path candidate
generation (§4.4.2), and drawn as return draws (§4.5.1). Multiple return paths MAY be resolved concurrently; the number is bounded by the packet
format constraint on SURB count (see [RFC-0004](../RFC-0004-hopr-packet-protocol/0004-hopr-packet-protocol.md)).

### 4.9 Worked example

Consider a node `A` seeking a 1-hop forward path to destination `D` through a diamond topology:

```mermaid
graph TD
    A -->|0.9| R1
    A -->|0.6| R2
    R1 -->|0.8| D
    R2 -->|0.7| D
```

_Fig. 2: Diamond topology with per-edge costs (example values)_

Phase 1 discovers two candidates:

| Path       | Edge costs | Path value |
| ---------- | ---------- | ---------- |
| A → R1 → D | 0.9 × 0.8  | **0.72**   |
| A → R2 → D | 0.6 × 0.7  | **0.42**   |

Both validate. The `WeightedCollection` stores them with total weight `W = 0.72 + 0.42 = 1.14`. A uniform draw `r ∈ [0, 1.14)`:

- `r < 0.72` → path `A → R1 → D` selected (probability ≈ 63 %)
- `0.72 ≤ r < 1.14` → path `A → R2 → D` selected (probability ≈ 37 %)

The lower-value path via R2 is still selected with significant probability, ensuring relay diversity. For clarity this example treats the stored
weight as equal to the path value. In the full model each weight is additionally scaled by the latency and capacity factors of §4.5 and tempered
(§4.5.1): with the default exponent `0.5` the stored weights are `√0.72 ≈ 0.85` and `√0.42 ≈ 0.65`, which moves the split to about 57 % and 43 % if
the shaping factors are neutral (the example does not set them). With the default 10 % of draws made uniformly at random (§4.5.1), the overall split
is about 56 % and 44 %.

## 5. Design considerations

**Multiplicative path value composition**: path value is the product of edge costs rather than their sum or minimum. This ensures that one very
low-quality edge can substantially reduce the probability of a path being selected, without completely preventing selection — a property useful for
graceful degradation when part of the network is degraded but still usable.

**DFS simple-paths over Yen's K-shortest-paths**: the HOPR hop bound (`MAX_INTERMEDIATE_HOPS = 3`) constrains the graph diameter to at most 4 edges
per path. Within this regime, DFS-based enumeration of simple paths is tractable even for dense topologies. Yen's algorithm adds pre-computation
overhead for maintaining auxiliary graphs, which is not justified when only a small candidate pool (default 50) is required at current network scale.

**Weighted random selection over greedy best-path**: always selecting the highest-value path would quickly concentrate traffic on a small number of
relay nodes, reducing anonymity-set size and creating a predictable relay fingerprint. Weighted-random selection ensures that a passive adversary
cannot trivially predict which relays carry a given flow.

**Two-phase forward search**: the final edge `(relay → destination)` may not have an open payment channel if the destination is a pure end-user rather
than an infrastructure node. Phase 1 would prune all paths through such relays because the funding check on the last edge would fail. Phase 2 extends
the search to find shorter forward paths and appends the destination as a final hop with a neutral cost, avoiding the exclusion of otherwise
high-quality routes.

**Cache TTL and refresh period**: with a TTL of 10 s and a refresh period of 5 s, the worst-case staleness of a cached path is approximately
`cache_ttl + refresh_period = 15 s`. A channel that closes during this window could be selected for a brief period. This trade-off is acceptable
because the validation step at cache-miss time provides a safety net, and the background refresh reduces the probability of serving stale entries
under steady-state traffic.

**Cache bypass for zero-hop and explicit paths**: zero-hop direct messages and caller-supplied intermediate paths are not suitable for caching.
Zero-hop paths depend only on key resolution, which is lightweight. Explicit paths are caller-controlled and may not be reusable across invocations.

## 6. Compatibility

Path-finding is a purely local mechanism; it reads the channel graph and the on-chain channel state but does not modify either. No wire-protocol
changes are introduced by this specification.

The configuration parameters listed in §4.7 MAY be tuned per deployment without affecting protocol correctness or interoperability. Changes to these
parameters affect only performance and selection probabilities.

The `EdgeValueFn` interface abstracts the cost function used during graph traversal. Deployments MAY substitute alternative cost functions (see §9)
without changing the candidate generation or weighted-selection mechanisms, provided the substituted function satisfies the admissibility contract in
§4.3.

## 7. Security considerations

**Deanonymisation via deterministic selection**: if the path selector were deterministic (always returning the highest-value path), a passive
adversary observing two flows with the same optimal path could link them to the same sender. Weighted-random selection (§4.5) ensures that flows
across the same source–destination pair will, over time, use different relay sets, reducing this linkage.

**Resource exhaustion**: the DFS enumeration is bounded by `max_paths` and the hop limit (`MAX_INTERMEDIATE_HOPS`). The cache is bounded by
`max_cache_capacity`. Together these bound the work of any single query and the memory retained across queries. They do not by themselves cap total
load — a cache miss still runs selection and validation, and explicit-path and zero-hop requests bypass the cache — so a deployment exposed to
untrusted callers SHOULD additionally impose request rate or concurrency limits.

**Random source**: all path draws use a cryptographically-secure generator (§4.5). Return paths are encoded into SURBs that the destination observes,
and the sequence of forward paths is visible to relays that see several of a sender's packets, so a predictable generator would help an observer
anticipate the next path in either direction.

## 8. Drawbacks

**Exponential enumeration cost**: DFS enumeration of simple paths is exponential in hop count. The bound on the number of intermediates keeps this
tractable in practice, but raising the bound would require either a different algorithm (§9) or a stricter `max_paths` cap.

**Staleness window**: a freshly broken channel may be selected during the window between the last cache refresh and TTL expiry (at most
`cache_ttl + refresh_period ≈ 15 s` in the default configuration). Applications that require immediate response to topology changes must accept either
higher cache churn or a lower TTL.

**Partial stake weighting**: channel balance now participates in path selection through the funding gate (§4.3) and the log-scaled capacity factor
(§4.5), reducing the chance of selecting an underfunded channel. Node stake as an independent reputation term is still not modelled, so two
adequately-funded edges of differing stake are treated alike.

**Within-pool diversity only**: the selector spreads a candidate pool over first relays and caps how often one relay recurs in later positions (§4.4,
§4.4.3), and tempering and exploration spread the draws (§4.5.1), but nothing tracks relay usage across successive requests. Repeated selections over
time may still concentrate traffic on a relay that recurs across many pools; a cross-request diversity constraint remains future work (§9, §11).

## 9. Alternatives

**Stake-aware path weighting**: channel balance is already incorporated through the funding gate (§4.3) and the log-scaled capacity factor (§4.5).
Folding node stake as an independent reputation term was considered but deferred because it introduces a further dependency on the settlement layer
(which may be observed with latency) and requires careful normalisation to avoid suppressing otherwise good-quality low-stake edges. See §11 for
future work.

**Anonymity-set constrained selection**: a selection constraint that enforces a minimum number of distinct relay nodes across the active path pool
(Dingledine et al. [02]) would limit re-identification risk from repeated selections. This was not adopted because it requires tracking path history
across requests and introduces stateful selection policy, adding complexity without a clear threat model for 4.0.x.

## 10. Unresolved questions

None at this time.

## 11. Future work

- **Stake-aware path weighting**: channel balance is already incorporated via the funding gate and capacity factor; the remaining work is to fold node
  stake or reputation into the weight as an independent term. Also listed in
  [RFC-0010](../RFC-0010-automatic-path-discovery/0010-automatic-path-discovery.md) §11.

- **Adaptive cache TTL**: reduce the TTL during periods of high graph churn (many channel open/close events observed on-chain) to decrease the
  staleness window at the cost of higher cache-miss rates.

- **Path-pool warming on session start**: pre-populate the cache for expected `(destination, hops)` pairs when a session is established, amortising
  path-finding latency across the first few message exchanges.

- **Anonymity-set diversity metric**: export an aggregate measure of relay diversity across active sessions as an observability signal, enabling
  operators to detect when path selection is converging onto a small relay set.

- **Yen's K-shortest-paths**: investigate using Yen's algorithm for candidate generation in configurations with higher hop bounds or larger network
  scale, where DFS enumeration may become intractable.

- **Bayesian edge scoring**: explore a Bayesian posterior model over edge reliability as an alternative to EMA-based scoring, to improve cold-start
  behaviour (few observations) and provide confidence intervals for path-value estimates.

- **Reactive path repair**: the reference implementation already rebuilds the cache when relay health changes (§4.7). Specify how relay health is
  judged (§4.3 rule 6) so that other implementations can repair paths the same way.

- **Path-selection telemetry**: export a metric (e.g., a histogram of chosen path values over time) to aid in tuning `edge_penalty` and
  `min_ack_rate`.

## 12. Update Log

- v1.2.0 (2026-12-25): Follows hoprnet `d83aa28` with hopr-api 8.0.0 and hopr-network-graph 0.18.0. Continuous latency score with a 0.5 multiplier for
  unmeasured latency, sliding-minimum intermediate latency, the intermediate delivery rate and starved relays (§4.1, §4.2). Funding without headroom,
  acknowledgement-rate scaling and relay health (§4.3). Weighted DFS edge order, the first-relay spread and the later-position cap (§4.4). Tempering
  and exploration for forward draws too, plausibility gating and a CSPRNG for all draws (§4.5). A refresh that finds no route drops the entry; new
  channel graph parameters (§4.7).

## 13. References

[01] Bradner, S. (1997). [Key words for use in RFCs to Indicate Requirement Levels](https://www.ietf.org/rfc/rfc2119.txt). _IETF RFC 2119_.

[02] Dingledine, R., Mathewson, N., & Syverson, P. (2004).
[Tor: The Second-Generation Onion Router](https://svn.torproject.org/svn/projects/design-paper/tor-design.pdf). _USENIX Security Symposium_.

[03] Efraimidis, P. S., & Spirakis, P. G. (2006). [Weighted random sampling with a reservoir](https://doi.org/10.1016/j.ipl.2005.11.003). _Information
Processing Letters_, 97(5), 181–185.
