# LazarusOW

An Overwatch Workshop mode for competitive scrims, combining in-game hero bans, match administration, spectator tools and structured match logs.

**Version:** 0.2 — automatic host protection, pending in-game validation.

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
5. To collect logs, enable the Workshop log generator and the Workshop Inspector log-file option in Overwatch.
6. Once tested, use the in-game share-code feature to create a lobby code.

## Automatic host protection

Under **Workshop Settings > 6. Log Generator**, the **Suspend Damage and Healing When Host Plays** toggle is enabled by default.

When enabled, individual damage and healing events are logged only while the current lobby host is a spectator. Each event checks the live host and their team, so the protection also applies when the host disconnects or changes during a match. Logging is suspended if no valid host is available, and resumes when a spectator takes ownership, provided the corresponding Damage* and Healing* settings are enabled.

Other event logs and player summaries are unaffected. Suspended damage and healing events are intentionally omitted, not buffered or reconstructed.

Test with Damage* and Healing* enabled: start with a spectator host, transfer ownership to a playing team member during live combat, verify that damage/healing rows stop while other logs continue, then transfer ownership to a spectator and verify that detailed logging resumes. Repeat by disconnecting the original host. This reduces high-volume Inspector output but does not guarantee that a client will never lag or crash.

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

The initial version uses a single native Workshop script to keep the integration easy to test and edit. No build step is required. Logging and the spectator scoreboard share one match timer. Detailed ability, damage and healing logging are disabled by default to limit server load.

Before using the mode in competitive scrims, verify hero bans and clearing, ready-up, round transitions, map completion, spectator HUD, log output, player summaries and server load with a full lobby. The current map settings are inherited from OWDB Scrim and should be reviewed for the desired map pool.

## Credits

LazarusOW is derived from the following Workshop modes:

- OWDB Scrim — a lean ScrimTime derivative with hero bans.
- [ScrimTime v1.69](https://workshop.codes/scrimtime) — scrim administration and legacy Flashpoint logging logic.
- [LogTime v1.60](https://workshop.codes/logtime) — structured match logging.

Credit for the original implementations belongs to their respective creators. No new license is asserted over third-party code; upstream licensing and redistribution terms have not been verified.

Overwatch and its Workshop are products of Blizzard Entertainment. This is an unofficial community project.
