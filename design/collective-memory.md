# Specification: Collective memory

**Product:** Cosmos
**Section:** Data › Statistics of all players
**Spec version:** 1.0
**Date:** 2026-12-28
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

*Memória coletiva* shows the player how everyone else lived the same story: what they found, what they chose, where they went first. It fits the theme of the game, in which memory only makes sense when it is shared.

It is not part of the MVP.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF80 | The game shows statistics of all players, of the types below. | Later |
| RF81 | The API delivers the statistics already calculated. | Later |

### Types of statistics

| Type | Source event ([`telemetry.md`](telemetry.md)) |
| --- | --- |
| Order of the destinations | `destination_finished` |
| Right answers in the translation moments | `symbol_tried` |
| Relics found | `item_collected` |
| Choices and endings | `ending_chosen`, plus an event for each choice that is included |

## Rules

| # | Rule |
| --- | --- |
| RN80 | The game only shows a statistic about something the player has already seen or done. |
| RN81 | Statistics come from the telemetry data. There is no separate collection. |
| RN82 | A statistic appears only after a minimum number of players (pending: P-16). |

1. The texts of the statistics are content, like every other text ([`scenes.md`](scenes.md), RN50).

## Screens

Where the statistics appear is pending (P-16).

## Pending

- **P-16**: where the collective memory appears, and the minimum number of players.
