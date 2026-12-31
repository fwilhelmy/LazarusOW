# LazarusOW

An Overwatch Workshop mode for competitive scrims, combining in-game hero bans, match administration, spectator tools and structured match logs.

**Version:** 0.4 — conservative stability improvements, pending in-game validation.

## Features

- In-game hero bans, with one ban per team and role restrictions.
- Player or captain ready-up and force-ready controls.
- Configurable setup timer and defender teleport.
- Map completion rules and spectator scoreboard.
- CSV-style Workshop Inspector event logs and per-hero statistics, including Flashpoint summaries.
- Optional server-load monitoring.

## Installation

1. Open [LazarusOW.txt](LazarusOW.txt) and copy its complete contents.
2. In Overwatch, create a custom game and open its settings.
3. Import the copied settings using the clipboard import control.
4. Configure the map pool and Workshop Settings for your scrim.
5. To collect logs, choose Light or Full in Logging Type and enable the Workshop Inspector log-file option in Overwatch.
6. Once tested, use the in-game share-code feature to create a lobby code.

## Logging configuration

All logging settings are under **Workshop Settings > 6. Log Generator**.

| Setting | Default |
| --- | --- |
| Logging Type | Light |
| Suspend Damage and Healing When Host Plays | On |
| Overload Limit (0 = Off) | 75 |
| Event Positions | On |
| Payload Progress Increment | 10% |
| Control Point Progress Increment | 33.333% |
| Player Stat Summary Frequency | Every Round End |

- **None:** disables the log generator and Inspector recording.
- **Light:** all supported event types except individual damage and healing records, including abilities and respawns.
- **Full:** Light plus individual damage and healing records, subject to host protection.

Push robot tracking (one-metre movement threshold) and respawn logging are automatic in Light and Full. The healing fallback accumulates non-self, non-health-pack healing when player summaries are enabled; it does not write individual healing events by itself. Setting a control point or payload increment to zero disables that progression stream.

Event Positions appends XYZ fields directly to supported player events. Disabled or unavailable coordinates are represented by empty fields. Push robot coordinates are independent of the position toggle. The CSV schema is identified by `,log_version,lazarusow,3`; consumers of the older schema must account for trailing coordinate columns.

### Log contract and coverage

See [LOG_CONTRACT.md](LOG_CONTRACT.md) and [log_schema.json](log_schema.json) for the exact schema 3 field order and consumer requirements. A `log_config` snapshot identifies the configured mode and options. A `detail_logging_state` record identifies effective combat logging eligibility at the beginning of each live round and whenever it changes, including host migration and overload. The direct combat protection checks remain unchanged. Schema 2 and legacy logs must remain readable; missing coverage metadata is not proof of full coverage.

### Hero bans

Light and Full logging record the selected bans at setup completion, immediately after the `setup_complete` event, once per round reaching live play:

```text
,hero_bans,<match_time>,<round>,<team_1_ban>,<team_2_ban>
```

Team fields identify the team selecting each ban, not an exclusive restriction on that team. Unselected or disabled built-in bans are represented by `None`. Use `log_config.hero_bans_enabled` to distinguish confirmed no selections from unknown native lobby restrictions. Tentative choices and cancellations during setup are not logged. No existing CSV columns or settings are changed.

## Automatic host protection

With protection enabled, Full logging writes individual damage and healing events only while the current host is a spectator. Each event checks the current host, so the protection applies to mid-match disconnects and ownership changes. Detailed logs are suspended when no valid spectator host is present and resume if a spectator becomes host. Other enabled logs and healing fallback accumulation continue.

Suspended events are omitted, not buffered. Host protection reduces high-volume Inspector output but does not guarantee crash-free gameplay.

To test, select Full, start with a spectator host, transfer ownership to an active player during combat, confirm detailed damage/healing output stops, then transfer ownership to a spectator and verify it resumes. Repeat with a host disconnect. Test None, Light and Full, both Event Positions settings, respawn classification, Push progress and healing summaries.

## Automatic overload protection

In Full mode, if detailed logging is eligible to run and Server Load Average stays at or above the configured overload limit for five consecutive seconds during live play, detailed damage and healing logs are suspended for the remainder of the match. The wait aborts if any condition becomes false. The default threshold is 75%; set it to 0 to disable this protection. This threshold is a starting point, not a measured safe limit. The protection resets when a new match initializes.

A single `,detail_logging_suspended,<match_time>,server_load,<average_load>` diagnostic marks the suspension; the unified `detail_logging_state` record supplies the effective eligibility state for downstream coverage. All other logging and the healing fallback remain active. Host migration protection is unchanged and operates independently. No gameplay speed, damage, healing or player controls are changed.

For testing, temporarily lower the threshold, select Full, and use a spectator host. Check that a sustained overload emits one marker and stops detailed damage/healing rows for the rest of the match, while other rows continue. Verify that a new match resets protection and that setting the threshold to zero disables overload protection. Restore the preferred threshold afterward.

## Stability changes

Kill cam is disabled by default. Independent rule conditions have been reordered to check configuration and match phase before more expensive values where appropriate. No scoreboard caching, HUD redesign, sampling or changes to existing CSV columns have been introduced.

## Default commands

Commands use the configured action bindings rather than fixed physical keys.

| Action | Binding |
| --- | --- |
| Ready / unready | Interact + Reload |
| Force team ready | Interact + Reload (hold) |
| Add setup time | Interact + Ultimate |
| Defender teleport | Interact + Jump |
| Ban selected hero | Interact + Melee |
| Clear team ban | Interact + Crouch |

## Development

The initial version uses a single native Workshop script to keep the integration easy to test and edit. No build step is required. Logging and the spectator scoreboard share one match timer. Light logging is the default to limit server load; Full adds detailed damage and healing.

Before using the mode in competitive scrims, verify hero bans and clearing, ready-up, round transitions, map completion, spectator HUD, log output, player summaries and server load with a full lobby. The current map settings are inherited from OWDB Scrim and should be reviewed for the desired map pool.

## Credits

LazarusOW is derived from the following Workshop modes:

- OWDB Scrim — a lean ScrimTime derivative with hero bans.
- [ScrimTime v1.69](https://workshop.codes/scrimtime) — scrim administration and legacy Flashpoint logging logic.
- [LogTime v1.60](https://workshop.codes/logtime) — structured match logging.
- [SupaScrim](https://workshop.codes/supascrim) — inspiration for spatial events, robot progression, respawns and healing fallback.

Credit for the original implementations belongs to their respective creators. No new license is asserted over third-party code; upstream licensing and redistribution terms have not been verified.

Overwatch and its Workshop are products of Blizzard Entertainment. This is an unofficial community project.
