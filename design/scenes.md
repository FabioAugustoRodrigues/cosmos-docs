# Specification: Scenes and content

**Product:** Cosmos
**Section:** Story › Scenes, dialogue, interaction and content files
**Spec version:** 1.13
**Date:** 2026-12-30
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

How the story reaches the player: scenes, dialogue, people to talk to and objects to examine. It also covers the content files, because every text of the game lives in them.

The lines are written and approved in Notion ([Prólogo](https://app.notion.com/p/4432052a266d814583cef67c0e2ccf53)) and copied only to the content files of `cosmos-frontend`, never to this repository.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF50 | **Scenes** run step by step from the content: lines, movement, sounds, waiting for the player to do something, change of place. | 2 |
| RF51 | **Dialogue box:** speaker name, text that appears letter by letter with the character's sound, and a portrait for the main characters. It stays at the bottom of the screen, or at the top when it would cover Rember. | 2 |
| RF52 | **Interaction:** the player talks to people and examines objects that are marked on the map. | 2 |
| RF53 | **Conditions:** a scene, line or object can depend on what the player has already seen or done. | 2 |
| RF54 | **Tutorials** happen inside the scenes, one new action at a time. | 2 |
| RF55 | The prologue has the 6 scenes below, in this order. | 2 to 4 |
| RF56 | **Content files:** written in YAML and converted to JSON when the game is built. | 1 |
| RF57 | **Content checker:** reads all the content and reports errors on every change. | 1 |
| RF58 | **Goal light and reward:** a light on the floor shows where the player does what the scene waits for, and doing it brings a short reward of light and sound. | 2 |
| RF59 | **Companion and carried light:** in Poeira Baixa, Kípi goes with Rember a little behind him (RN128), and the light of the candle goes with whoever carries it, while the rest of the room is dark. | 2 |

### Scenes of the prologue

| # | Scene | ID | Place | Approx. time | What the player learns | Phase |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | In the dark | `scene_prologue_1_village`, then `scene_prologue_1_dark` | The village and Rember's house, Poeira Baixa | 4 min | To walk, talk and examine | 2 |
| 2 | The journey | `scene_prologue_2_journey` | The ship | 2 min | To open the map and fly | 3 |
| 3 | The camp | `scene_prologue_3_camp` | Margem Fria | 5 min | Nothing new | 3 |
| 4 | The capsule | `scene_prologue_4_capsule` | The old ship, Margem Fria | 4 min | To examine closely and open the notebook | 3 |
| 5 | The translator | `scene_prologue_5_translator` | The ship | 2 min | Nothing new | 4 |
| 6 | The documentation center | `scene_prologue_6_center` | Querna, then the ship | 6 min | To translate | 4 |

## Rules

| # | Rule |
| --- | --- |
| RN50 | No text the player sees is written in the code. It all comes from the content files. |
| RN51 | Every piece of content has an ID in English with a prefix for its type, keeping proper names as they are, without accents: `item_teddy_bear`, `place_poeira_baixa`, `character_unica`. An ID never changes after it is used in a released version (product decision, 2026-12-28). |
| RN52 | No line uses the names or the format of Earth's days, weeks and hours (pending: P-09). |
| RN53 | The dialogue box only shows a name Rember already knows. Until then, it shows a description of the person (pending: P-08). |
| RN54 | Optional conversations and objects never block the scene. The mandatory ones must happen before the scene moves on. |
| RN55 | An error found by the content checker stops the change on GitHub Actions. |
| RN56 | The songs and the fossil names are the same in every language. |
| RN57 | Sevrin and Jardim Alto do not appear in the prologue. |
| RN58 | A line too long for the dialogue box continues in another box, without cutting words (product decision, 2026-12-28). |
| RN59 | The text never goes on alone. While it appears, the key completes it. When it is complete, the four-pointed star shows, and the key goes to the next line. Rember does not walk during a conversation (product decision, 2026-12-28). |
| RN110 | Each scene of the story happens only once in each game (product decision, 2026-12-28). |
| RN111 | The script of a scene and its lines are in separate files, linked by ID, so that a translation changes only the lines (product decision, 2026-12-28). |
| RN112 | During a scene, the player controls Rember only when the scene waits for them, and the doors do not work. Only the scene itself changes the place. |
| RN113 | Rember interacts with the closest person or object in front of him, only when he is near it. When he can reach something optional that he has not seen yet, the four-pointed star shows above it. From farther away, it is a glint (RN126). What the scene waits for always has the star, even from far away, except when he has to search for it (RN122) (product decision, 2026-12-29). |
| RN114 | An interaction can be repeated and says the same, unless the content has something else for later (product decision, 2026-12-28). |
| RN120 | The goal light is ivory and gets weaker and stronger slowly. It becomes stronger when Rember steps on it. Optional people and objects never have it (product decision, 2026-12-29). |
| RN121 | The light of the reward takes less than one second. The only text that changes with it is the sign of the objective ([`objectives.md`](objectives.md), RF141). The conversation or action of the goal starts only when the light ends, so that the notes and the voices do not mix. Each goal plays the next notes of the main theme ([`art-and-sound.md`](art-and-sound.md), RN97), so that the player learns the melody little by little (product decision, 2026-12-29). |
| RN122 | What the player has to search for has no mark from far away. It makes a sound from time to time, louder when Rember is closer. If the search takes too long, the goal light and the star show, so that nobody gets stuck. |
| RN123 | Kípi never translates for the player. She comments, counts and keeps things (product decision, 2026-12-29). |
| RN124 | The song does not appear in the prologue and nobody mentions it (product decision, 2026-12-29). |
| RN125 | A conversation can start when Rember passes by a place, once in each game, without stopping the objective. It is part of the story, so it does not count as a discovery (product decision, 2026-12-29). |
| RN126 | Everything optional and not seen yet shines from afar: a star with a soft light above the person or object, with a stronger flash from time to time, each one at its own moment. All of them show, at any distance, except in a room without any light, where only what the scene waits for is marked, so that the dark keeps its weight. A glint disappears after the player sees what it marks, and comes back only when there is something new to see. It has no text, and never marks what has to be searched for (RN122) or a secret (RN151) (product decision, 2026-12-29). |
| RN127 | Before the player walks, Kípi says in one short conversation which house is theirs, so that the first objective is clear (product decision, 2026-12-30). The first conversation with other people starts alone, soon after the player learns to walk, so that everyone finds out that people are worth talking to. It is short, and the way is free when it ends (product decision, 2026-12-29). |
| RN128 | For now, Kípi is only in Poeira Baixa. When Rember leaves for work, she stays to take care of the house, and he travels alone. She sends him a few short messages, on strips of paper, that he only reads in the ship (product decision, 2026-12-30). |
| RN129 | The first clue about the chess knight is in scene 4: next to a seat of the old ship, a grid of small squares scratched by hand, and a pawn held in the ice, with the same base as the knight. It is optional, Rember does not take the pawn, and what he says depends on whether the player looked at the knight at home (RF53) (product decision, 2026-12-30). |

## Content

1. Types of content: scenes and lines, journal excerpts, symbols and words, items, places, characters, revelations, interface texts and collective memory statistics.
2. The files are in `cosmos-frontend`. The exact format is documented there.
3. The backend does not read these files. It stores only IDs, such as `item_teddy_bear`.
4. Texts are separated by language (RNF05). At release there is only Portuguese.

### What the checker verifies

| Check | Rule |
| --- | --- |
| Every ID is unique, and every ID that is referred to exists | RN07, RN51 |
| Every room has the minimum size | RN09 |
| Every translation moment has 3 or 4 options, all of them already seen | RN30, RN31 |
| Every translation moment has a clue available before it | RN35 |
| Every group has the right number of excerpts | RF20 |
| No line uses weekdays or other words from the forbidden list | RN52 |
| The name Ada does not appear before the signature | RN24 |

Each check enters the checker together with the type of content it reads.

## Screens

| Screen | Requirements |
| --- | --- |
| Room with people and objects to interact with | RF52 |
| Dialogue box | RF51 |
| Call, message and radio | RF50 |

## Pending

- **P-08**: which name the dialogue box shows for people Rember does not know.
- **P-09**: how time is measured in daily life.
