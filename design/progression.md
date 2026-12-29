# Specification: Progression

**Product:** Cosmos
**Section:** Story › Destinations, revelations, confrontation and endings
**Spec version:** 1.1
**Date:** 2026-12-28
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

How the story advances. Progress is what the player and Rember know: nothing here depends on strength, level or equipment. The three mandatory destinations can be visited in any order, so the big story moments depend on **how many** destinations were finished, never on which ones.

The scenes themselves are in Notion ([Estrutura da História](https://app.notion.com/p/4302052a266d81879c8bf77978f353b0) and [História](https://app.notion.com/p/27b2052a266d80ef958adfaf38a964a2)). This file is the source of truth for when each one happens.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF10 | The game has three parts: a linear prologue, an open world and a linear final part. | 4 (prologue), Later (the rest) |
| RF11 | Each mandatory destination can be finished. | Later |
| RF12 | **Revelations** happen when one, two and three destinations are finished. | Later |
| RF13 | Before the final part, the game warns the player that there is no way back. | Later |
| RF14 | **Confrontation** with Sevrin: a conversation in which the player answers with what they gathered (translated excerpts, words, items, what they saw on Earth). | Later |
| RF15 | **Three endings**, chosen by the player: publish everything, publish a part, give in. In the second, the player chooses what to publish: only the language, only the letter or only the location. | Later |
| RF16 | **Epilogue:** in endings 1 and 2, in Poeira Baixa, with Seiva and Única. In ending 3, Rember alone with the language (under review: P-28). | Later |

## Rules

| # | Rule |
| --- | --- |
| RN10 | A destination is finished when its translation moment is solved and its four excerpts are open (pending: P-01). |
| RN11 | A revelation depends only on the number of finished destinations. Any order must work, and the tests cover every order. |
| RN12 | The revelations follow the table below. |
| RN13 | The scene in which Seiva chooses not to know happens when Poeira Baixa is finished, whatever the order (under review: P-29). |
| RN14 | The final part starts when the player decides to leave for it, after the third revelation and after the warning. Until then, the open world stays available (pending: P-02). |
| RN15 | Giving in is always available in the confrontation, even to the most curious player, and is never presented as a punishment. |
| RN16 | More curiosity gives more arguments in the confrontation. What the arguments change is pending (P-03). |
| RN17 | There is no combat, weapon, experience, level or attribute. |

### Revelations

| Finished destinations | What Rember understands | What happens next |
| --- | --- | --- |
| 1 | The journal was written by a woman, about a home he does not know | Nothing else |
| 2 | **The turning point:** the language is the origin of humanity, and there is an Archive | First, Rember becomes certain he is being watched: Próxi uses a word that existed only in the notebook (pending: P-04). Then the lowest point: the ship receives the broadcast in which Sevrin announces the Memory Reform |
| 3 | Where Earth is, and that the date of the Return has already passed: the Crisis is the predicted fall | Míro intercepts Rember and takes the ship off the Empire's radar (pending: P-02) |

For the first two revelations to work in any order, each group of excerpts must carry the needed information: [`journal.md`](journal.md), RN22 and RN23.

### Prologue

The prologue has 6 scenes in a fixed order, listed in [`scenes.md`](scenes.md), RF55. It ends with the title of the game and the three destinations on the star map.

## Screens

| Screen | Requirements |
| --- | --- |
| Warning before the final part | RF13 |
| Confrontation | RF14 |
| Choice of ending | RF15 |

## Pending

- **P-01**: what finishes a destination.
- **P-02**: when Míro intercepts Rember.
- **P-03**: what the arguments change in the confrontation.
- **P-04**: where Próxi says the word from the notebook, and which word.
