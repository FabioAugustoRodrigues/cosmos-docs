# Specification: Journal

**Product:** Cosmos
**Section:** Story › The journal and its 16 excerpts
**Spec version:** 1.0
**Date:** 2026-12-28
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

The journal is the spine of the story. Rember finds the whole text in the capsule of the prologue; the difficulty is **reading** it. It is divided into 16 excerpts, and each place teaches what is needed to read a group of them.

This file says which excerpts exist, when each group can be read and what each group must tell. The texts are creative work: they are written in Notion and enter the game as content. How the player translates is in [`translation.md`](translation.md).

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF20 | The journal has 16 excerpts, divided into the groups below. | 3 |
| RF21 | An excerpt is either closed (shows only symbols) or open (shows the text in Rember's words). | 3 (closed), 4 (open) |
| RF22 | Some excerpts have damaged pages, shown with stains. The second copy, in Campo das Quilhas, completes them. | 3 (stains), Later (second copy) |

## Groups

| Excerpts | Where they can be read | What they tell |
| --- | --- | --- |
| `excerpt_01`, `excerpt_02` | Prologue, documentation center | The key phrase and a short phrase about who writes |
| `excerpt_03` to `excerpt_06` | Poeira Baixa | The home (a single moon, tides, sea, seasons) and personal memories |
| `excerpt_07` to `excerpt_10` | Fornalha Fria | The Archive, the calculation of the cycles, that there is a set date and why |
| `excerpt_11` to `excerpt_14` | Campo das Quilhas | The night sky and the confession: the flight was rushed and people were left behind |
| `excerpt_15` | Earth | The way to the Archive |
| `excerpt_16` | The Moon, inside the Archive | The signature |

The number is only an identifier. It does not set the reading order of the open world.

## Rules

| # | Rule |
| --- | --- |
| RN20 | The whole journal is in the notebook since scene 4 of the prologue. Excerpts are never found or collected: they become readable. |
| RN21 | Each excerpt belongs to exactly one group, and no group depends on another group of the open world. |
| RN22 | Each open world group (Poeira Baixa, Fornalha Fria, Campo das Quilhas) has at least one excerpt that refers to the Archive. This way, any two destinations are enough for the second revelation ([`progression.md`](progression.md), RN12). |
| RN23 | Each open world group has at least one excerpt in which the reader notices a woman talking about her home. This way, any destination is enough for the first revelation. |
| RN24 | The signature is the last excerpt to open. Before that, the name Ada appears nowhere the player can see: not in lines, tab titles, item pages or settings. |
| RN25 | The two excerpts of the prologue do not reveal that the author is a woman. |
| RN26 | Only excerpts of the Campo das Quilhas group are damaged, so that the other destinations never depend on the second copy (pending: P-05). |
| RN27 | The excerpts say that a date exists. Rember converts it to the current calendar, and learns that it has passed, only in the third revelation. |

RN22 and RN23 are product decisions of 2026-12-28. The texts of the groups must be written to respect them.

## Pending

- **P-05**: which excerpts are damaged.
