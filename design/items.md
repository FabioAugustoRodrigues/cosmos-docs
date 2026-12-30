# Specification: Items

**Product:** Cosmos
**Section:** Mechanics › Items and relics
**Spec version:** 1.2
**Date:** 2026-12-30
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

Items give **knowledge, not power**. They help to translate, open places and conversations, and become arguments in the confrontation. Some have an emotional cost: showing a relic to someone can hurt them.

Part of the fun is irony: Rember does not know Earth, but the player does. A vinyl record is, for him, a circular object with spiral grooves.

The approved descriptions are in Notion ([Estrutura da História](https://app.notion.com/p/4302052a266d81879c8bf77978f353b0), section 8). Items are not part of the MVP.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF40 | The game has five types of item (table below). | Later |
| RF41 | The player collects an item by examining it or by receiving it from someone. | Later |
| RF42 | Each collected item becomes a page of the notebook, with a drawing, a description and what it revealed. | Later |
| RF43 | The player can show certain items to certain characters, who react. | Later |
| RF44 | The game has the 10 relics below. | Later |

### Types

| Type | Purpose | Notebook tab |
| --- | --- | --- |
| Journal excerpts | The spine of the main mission. Mandatory | *Diário* |
| Relics | Objects from the Exodus or echoes of Earth. They give lore and sometimes a new word | *Coisas* |
| Notes from those who tried before | Notebooks of researchers who looked for the origin and stopped halfway | *Coisas* |
| Empire records | Orders and documents that show the surveillance growing | *Coisas* |
| Maps and coordinates | Make a new place appear on the star map | *Coisas* |

### Relics

| # | Relic | ID | Where | What it changes |
| --- | --- | --- | --- | --- |
| 1 | Chess piece, a knight | `item_chess_knight` | Poeira Baixa, in Rember's house | The mystery that belongs to Rember: he does not know what it is, and finds out only on Earth (RN47) |
| 2 | Music box | `item_music_box` | Feira dos Cascos | Plays the melody of the song. Showing it to someone hurts (under review: P-28) |
| 3 | Vinyl record | `item_vinyl_record` | Feira dos Cascos | Nothing defined |
| 4 | Toy globe | `item_toy_globe` | Pedra do Eremita | On Earth, Rember recognizes the continents |
| 5 | Stopped wristwatch | `item_stopped_watch` | Campo das Quilhas | Nothing defined |
| 6 | Seed in a vial | `item_seed_vial` | Campo das Quilhas | On Earth, the same plant grows free and confirms the origin |
| 7 | Photograph of a beach | `item_beach_photo` | Campo das Quilhas | Nothing defined |
| 8 | The Pale Blue Dot | `item_pale_blue_dot` | Campo das Quilhas, in a ship of the last wave | Becomes readable when Rember reaches Earth |
| 9 | Plaque with a warning | `item_warning_plaque` | Mars | Rember can already read it. The first physical proof |
| 10 | Teddy bear | `item_teddy_bear` | Earth | Nothing defined |

## Rules

| # | Rule |
| --- | --- |
| RN40 | No item gives power: there is no weapon, equipment or attribute. |
| RN41 | Apart from the journal excerpts, every item is optional. The game can be finished without any of them. |
| RN42 | Descriptions are written from Rember's point of view. They never name the object as the player knows it and never mention Earth. |
| RN43 | No relic shows writing in the original language before Rember learns the alphabet. The only relic with text is the plaque on Mars. |
| RN44 | In Feira dos Cascos, relics are given for free: the sellers think they are useless. |
| RN45 | An item can have a cost: showing the music box hurts someone, because it proves the song came from somewhere else (under review: P-28). |
| RN46 | Relics that change on Earth (toy globe, seed, Pale Blue Dot) only change for players who collected them. |
| RN47 | Rember finds out what the chess knight is only on Earth: a piece of a game that needs two people. Only then can its label be written (product decision, 2026-12-30). The first clue is in RN129 of [`scenes.md`](scenes.md). |

1. Target: 20 to 30 optional items, counting the relics. The complete list is pending (P-06).

## Screens

| Screen | Requirements |
| --- | --- |
| Item page, in the *Coisas* tab | RF42 |
| Choosing an item to show to a character | RF43 |

## Pending

- **P-06**: the complete list of items.
