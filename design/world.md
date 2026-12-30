# Specification: World

**Product:** Cosmos
**Section:** World › Places, star map, travel and maps
**Spec version:** 1.6
**Date:** 2026-12-30
**Status:** Confirmed

---

## Context and goal

Where the game happens and how the player moves between places. The world is small, and a place only exists for the player once Rember knows about it: *you do not look for what you do not know exists*.

What happens in each place is told in Notion ([Estrutura da História](https://app.notion.com/p/4302052a266d81879c8bf77978f353b0), section 3). This file is the source of truth for the list of places, their size and how each one appears. `(pending: P-NN)` marks a rule that is the current default and still waits for a decision in [`open-questions.md`](open-questions.md).

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF01 | Each place is made of rooms, and the player walks from one room to another through doors and passages. | 2 |
| RF02 | Rooms are maps made in Tiled. Special points (characters, objects, doors) are marked on the map and point to the content by ID. | 2 |
| RF03 | **Star map:** opened in the ship, shows the places Rember knows and lets the player choose where to go. Later, the menu also shows it, only to look at ([`objectives.md`](objectives.md), RF144). | 3 |
| RF04 | **Travel:** the ship takes Rember to the chosen place. The prologue teaches the player to open the map and fly the ship. | 3 |
| RF05 | **Clues:** certain scenes and items make a new place appear on the star map. | 3 |
| RF06 | **The ship** is the center of the open world: star map, notebook and calls with Única. | 3 (map), 4 (calls) |
| RF07 | **Walking:** Rember walks in eight directions, at the same speed in all of them, and is stopped by walls, furniture and people. The camera keeps Rember in the middle of the screen, also at the edges of the room (product decision, 2026-12-29). He answers to the key at once, reaches his speed and stops in a moment without sliding, and the camera follows him a few pixels behind (product decision, 2026-12-30). | 2 |

## Rules

| # | Rule |
| --- | --- |
| RN01 | A place appears on the star map only after its clue was found (tables below). An unknown place gives no sign that it exists. |
| RN02 | Poeira Baixa, Fornalha Fria and Campo das Quilhas appear together, at the end of the prologue. |
| RN03 | In the open world, the player visits the known places in any order and as many times as they want. |
| RN04 | Margem Fria and the documentation center cannot be visited again after the prologue. |
| RN05 | Earth stays hidden until the third revelation ([`progression.md`](progression.md), RN12). Before that, no text, map or interface names it or hints at it. |
| RN06 | Optional places are never needed to finish the game. |
| RN07 | Every special point on a map refers to an ID that exists in the content. The content checker guards this ([`scenes.md`](scenes.md), RN55). |
| RN08 | Every map is checked and adjusted in Tiled by a person before it enters the game, even when AI generated it. |
| RN09 | Every room is at least 40 × 23 tiles (product decision, 2026-12-28). What is around it can be seen, so the drawing continues outside, or the room ends in the dark. |

## Places

### Prologue

| Place | ID | Rooms | Appears on the map |
| --- | --- | --- | --- |
| Poeira Baixa (the village outside, `poeira_baixa_village`, and Rember's house, `rember_house`) | `place_poeira_baixa` | 2 | Known from the start |
| Rember's ship | `place_rember_ship` | 1 | Not on the map: it is where the map is |
| Margem Fria | `place_margem_fria` | 2 to 3 | Work message, scene 1 |
| Documentation center, in Querna | `place_documentation_center` | To be defined in item 4.2 | Call with Única, scene 5 |

### Mandatory destinations

| Place | ID | Type | Rooms | Key |
| --- | --- | --- | --- | --- |
| Poeira Baixa | `place_poeira_baixa` | Planet | 3 to 4 | Sound and vocabulary |
| Fornalha Fria | `place_fornalha_fria` | Planet | 3 to 4 | The language of the machines |
| Campo das Quilhas | `place_campo_das_quilhas` | Desert planet | 3 to 4 | The sky |

What each key opens: [`journal.md`](journal.md).

### Optional places

They give no translation key. They give relics, lore and extra arguments for the confrontation.

| Place | ID | Type | Rooms | Clue |
| --- | --- | --- | --- | --- |
| Pedra do Eremita | `place_pedra_do_eremita` | Asteroid | 1 to 2 | Someone mentions a strange man who came to ask about the songs (under review: P-29) |
| Posto da Fila | `place_posto_da_fila` | Space station | 1 | After the first trip of the open world, the ship warns that energy is low |
| Feira dos Cascos | `place_feira_dos_cascos` | Small planet | 1 | A rumor heard in Posto da Fila |
| Lua da Unificação | `place_lua_da_unificacao` | Moon | 1 | An Empire document found in Fornalha Fria |

### Final part

Linear, in this order: Mars, Earth, the Moon and Jardim Alto. The epilogue returns to Poeira Baixa in endings 1 and 2.

| Place | ID | Size |
| --- | --- | --- |
| Mars | `place_mars` | Short |
| Earth | `place_earth` | A small area, free to explore |
| The Moon (the Archive) | `place_moon` | Short |
| Jardim Alto, in Querna | `place_jardim_alto` | To be defined when it is planned |

If something must be cut, the first candidates are the one-room optional places, Pedra do Eremita and Mars.

## Maps

1. AI can generate a map file from a description of the room, using a tileset chosen before.
2. Tile size and screen size: [`art-and-sound.md`](art-and-sound.md), RF90.
3. Before a place is planned, its rooms are listed here with their IDs.

## Screens

| Screen | Requirements |
| --- | --- |
| Room | RF01, RF02, RF07 |
| Star map | RF03, RF05 |
| Ship cabin and flight | RF04, RF06 |

## Pending

None.
