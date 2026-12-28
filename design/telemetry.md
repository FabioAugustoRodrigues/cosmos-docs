# Specification: Telemetry

**Product:** Cosmos
**Section:** Data › Game events and dashboards
**Spec version:** 1.0
**Date:** 2026-12-28
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

The game sends events so that we can see where it is too hard, where players give up, how long each scene takes and which errors happen. The same data feeds the [collective memory](collective-memory.md).

Telemetry is not part of the MVP. In the closed test, we learn by watching and talking to the players. The *send events* port exists since phase 1, connected to an adapter that does nothing.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF70 | The game sends the events below to the API. | Later |
| RF71 | Events are sent in batches. | Later |
| RF72 | A Grafana dashboard, connected to PostgreSQL, shows difficulty, where players stop, time per scene and errors. | Later |
| RF73 | The game tells the player that it collects anonymous usage data. | Later |

### Events

| Event | When | Used for |
| --- | --- | --- |
| `scene_started` | A scene begins | Time per scene, where players stop |
| `symbol_tried` | The player chooses an option in a translation moment, right or wrong | Difficulty |
| `item_collected` | An item enters the notebook | Exploration |
| `destination_finished` | A destination is finished | Order of the destinations |
| `ending_chosen` | The player chooses an ending | Endings |
| `error_happened` | The game fails | Bugs |

The final list is confirmed when telemetry is planned.

## Rules

| # | Rule |
| --- | --- |
| RN70 | Each event has a unique code. The backend ignores an event it already received. |
| RN71 | The events table only receives new data. Nothing is edited or deleted (pending: P-15). |
| RN72 | No event carries personal data. The player is identified only by an anonymous code (pending: P-15). |
| RN73 | Events refer to content by ID, never by text. |
| RN74 | Only the team has access to the dashboard. |

1. Later, the same Grafana also monitors the server and the API.

## Pending

- **P-15**: what the Brazilian data protection law (LGPD) requires for the anonymous code and for a table where nothing is deleted.
