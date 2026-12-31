# LazarusOW log contract — schema 3

Status: source-level contract, pending validation against real Overwatch exports. The Workshop producer is `LazarusOW.txt`. The accompanying [machine-readable field manifest](log_schema.json) lists ordered fields for every emitted event. The application release (v0.4) and log schema version (3) are independent.

## Envelope and version negotiation

- Records are Workshop Inspector text lines with a clock prefix such as `[00:00:00]` followed by a CSV-style payload starting with a comma and event type. Examples below show only the payload. Accept the actual export clock format; retain source line order and original text where debugging requires it.
- `log_version,lazarusow,3` identifies this contract. It is followed by the existing `match_start` and a new `log_config` record. Earlier LazarusOW schema 2 has the same gameplay field layouts but no configuration or unified state metadata. Unversioned ScrimTime/LogTime and other producer versions need their own adapters. Do not assume an unknown version is schema 3.
- The schema manifest lists fields *after* the event token; it does not include the Inspector prefix or the leading empty CSV field. Existing gameplay fields and ordering are unchanged from LazarusOW schema 2. Preserve trailing empty CSV fields; do not infer field positions from non-empty values.
- This is CSV-style output, not guaranteed fully escaped RFC 4180 CSV: Workshop interpolates names and other values without a general CSV escaping routine. Validate field counts and types; malformed or ambiguous rows must be diagnosed, not silently shifted or guessed.
- Match time is accumulated live-game time in seconds, not wall-clock time or countdown remaining. It can repeat at round transitions, during setup, or because of precision. Use source-line order as a tie-breaker; match round is explicit only on the events that declare it. A wall-clock timestamp is not a substitute for match time without an established alignment. Round-end is not match-end; only `match_end` is the producer's explicit completion marker. Even that does not prove that every event was exported.
- Empty fields and textual null sentinels (e.g. `None`, `Null`, depending on Workshop formatting) must be interpreted in field context. Numeric zero, including coordinate zero and boolean false, is valid. Boolean game fields may appear as 0/1 or true/false; the new config/state flags are explicitly 0/1. Resolve team names relative to each file's match_start, not a global team identity. Normalize hero names via reference data; preserve unresolved names and diagnose them.

## Configuration and coverage (new in schema 3)

```csv
,log_version,lazarusow,3
,match_start,0,New Queen Street,Push,Team 1,Team 2
,log_config,0,full,1,1,75,5,10,33.3,round,1,1
,detail_logging_state,0,1,1,full
,detail_logging_state,360,1,0,playing_host
,detail_logging_state,420,1,1,full
,detail_logging_suspended,580,server_load,78
,detail_logging_state,580,1,0,server_load
```

Illustrative records, not captured exports. `log_config` is a match-initialization snapshot, emitted in Light and Full. None disables the generator and produces no contract records.

| Field after event token | Type / meaning |
| --- | --- |
| match_time | seconds |
| logging_type | light or full |
| positions_enabled | 0/1 |
| protect_playing_host | 0/1 |
| overload_limit | percentage, 0 disables |
| overload_duration_seconds | 5 |
| payload_progress_increment | percentage, 0 disables stream |
| point_progress_increment | percentage, 0 disables stream |
| player_summary_frequency | round / match / off |
| hero_bans_enabled | 0/1, built-in system only |
| robot_step_m | 1, nominal movement threshold |

`detail_logging_state,match_time,round_number,enabled,reason` is the **effective eligibility** of individual damage and healing records, not a second configuration setting. One global rule emits a snapshot on its first live evaluation in each round and again when the effective state/reason changes during live play. It does not poll or log every combat event, cache the combat guard, or change logging settings. A marker may be observed on the same tick as gameplay events; the monitor is observational, and scheduling/order at transition boundaries is not guaranteed. No separate transitions are emitted during setup or between rounds; the next live round snapshot provides the baseline. Treat unobserved intervals conservatively.

| enabled | reason | Meaning |
| --- | --- | --- |
| 1 | full | Full selected and both protection gates allow detailed events |
| 0 | light | Detailed events intentionally disabled |
| 0 | playing_host | Host protection enabled, host on playing team |
| 0 | host_unavailable | Host protection enabled, no host available |
| 0 | server_load | Overload latch active |

Priority is Light, overload latch, then host protection, otherwise Full. A spectator host is identified using the existing direct guard (Host Player non-null and Team Of(Host Player) == All Teams). Host protection is reversible; overload is latched for the remainder of the match. The existing `detail_logging_suspended,time,server_load,average` marker remains an overload diagnostic only; do not count it as a second independent state interval. It may corroborate or bound a transition if the state record is missing. The state monitor and direct combat guards use the same predicate; no caching is used for protection.

Consumer requirements:
- Build damage/healing eligibility intervals within live-round windows; use explicit state snapshots and transitions. A missing initial marker, conflicting records, truncation or unsupported format means unknown/partial coverage, not Full by default. Preserve map/round/fight coverage separately from actual observed event totals. Do not fill missing time or missing families with zero. A fully eligible interval with no recorded events is only an observed zero when source integrity is adequate.
- A state marker is eligibility evidence, not delivery confirmation; dropped or censored records, file truncation and same-tick ordering can still affect completeness. Surface contradictions and ambiguous boundaries. No attempt is made to recover events that were suspended. Historical schema 2 overload markers indicate a known cutoff; host transitions are not recorded there.
- Player summaries, kills and other light events are independent of detailed combat eligibility. Summary healing fallback is not a reconstruction of individual healing interactions.

## Positions and gameplay fields

The exact ordered columns are in `log_schema.json`. Prefix columns of existing gameplay rows are unchanged. The following groups define the position suffix:

| Events | Suffix |
| --- | --- |
| kill, damage, healing | actor_x, actor_y, actor_z, target_x, target_y, target_z |
| hero_spawn, hero_swap, ability_1_used, ability_2_used, offensive_assist, defensive_assist, ultimate_charged, ultimate_start, ultimate_end, remech_charged, dva_remech, echo_duplicate_start, echo_duplicate_end, respawn | actor_x, actor_y, actor_z |
| mercy_rez | target_x, target_y, target_z only |
| push_progress | robot coordinates in its base schema, independent of Event Positions |

Positions are world coordinates sampled when the rule records the event; use nullable finite numbers. The position toggle always preserves the suffix width with empty fields when disabled, and invalid/missing participant coordinates are empty. No interpolation or continuous player tracking is implied. Assist positions are sampled when assist counters increase; D.Va ultimate/re-mech detection and respawn/re-z classification use existing delayed heuristics. Environmental kills may lack an attacker; do not assign victim position to a fictitious attacker. `remech_charged` includes ultimate_id before XYZ. Ultimate identifiers are player-local, not globally unique; preserve raw values and namespace by source/map and player as required.

`respawn` means a player was observed alive after death; `mercy_rez` is inferred from being outside spawn with a Mercy present, not authoritative attribution. Preserve this uncertainty. `hero_spawn` identifies hero selection, not every respawn. `push_progress` samples robot XYZ when movement is at least one unit from the last logged sample, along with team objective occupancy; neither the path nor counts alone establish barricade distance or match winner. `objective_captured` can be an ownership change in Control/Flashpoint rather than a completed capture. Existing score fields may not reliably represent distance or the winner in every mode.

`hero_bans,time,round,team_1_ban,team_2_ban` records confirmed built-in selections at setup completion. Team fields identify the selecting side, not exclusive restrictions. With hero_bans_enabled=1, None means no selection; with hero_bans_enabled=0, native lobby restrictions are unknown, even if both fields are None. No lobby ban detection is implemented. Repeated selections across rounds are not independent map bans. Remap both side-specific fields when merging side-swapped files. Missing records in historical logs mean unknown, not confirmed no bans.

`player_stat` retains the original 38-field cumulative snapshot format. Do not sum successive cumulative snapshots indiscriminately. When native Healing Dealt is zero, the producer may substitute accumulated non-self, non-health-pack healing for the registered hero. This is a fallback, not a separate event or a guarantee of exact native-stat equivalence. Summaries may be round-end, match-end or off; missing snapshots must not erase valid event-derived roster/hero evidence.

## Compatibility and validation

- Schema 2: same gameplay column layouts; no `log_config` or `detail_logging_state` guarantee. Hero bans and overload marker depend on the producer revision. Preserve unknown coverage and distinguish absent ban records.
- Legacy unversioned formats: retain existing base field layouts; support known censored kill token `****` only when its payload matches a kill. Legacy remech_charged can differ in field count; use producer/version and validated shape, not positional guessing. Do not treat legacy separate position events as inline positions.
- Unknown events/version: preserve raw/payload evidence and surface diagnostics; do not silently discard or coerce. Metadata and robot/respawn records are not new fight-engagement signals by default.
- Test Light, Full, both position states, None, first and subsequent rounds, host transfer/disconnect/resume, overload latch/reset, missing/ambiguous records, explicit match completion vs truncated round-end, zero/null coordinates, ban disabled vs no selection, split-side remapping, and legacy fixtures. No new event is required in legacy logs.
- Before treating schema 3 as production-validated, export real logs from Overwatch and compare field counts/types and state markers against actual game conditions. Source checks alone cannot prove Workshop imports, runtime rule scheduling, Inspector delivery, or server performance.
