# Specification: Translation and notebook

**Product:** Cosmos
**Section:** Mechanics › Translation moments and the notebook
**Spec version:** 1.1
**Date:** 2026-12-28
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

Translation is the main mechanic, and it is a middle ground. In the important moments, the player links a symbol of the journal to a word or a drawing, using something they saw or heard in the world. Rember translates the rest by himself. The player must feel that **they** discovered the meaning, without the game becoming a hard puzzle.

Everything happens in Rember's notebook, which is also the inventory. The excerpts are listed in [`journal.md`](journal.md).

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF30 | **Notebook:** opened by the player from scene 4 of the prologue on. It has three tabs: *Diário*, *Palavras* and *Coisas*. | 3 |
| RF31 | ***Diário* tab:** the 16 excerpts, closed or open ([`journal.md`](journal.md), RF21). | 3 |
| RF32 | ***Palavras* tab:** each discovered symbol, with its meaning and where Rember learned it, such as the name of a place or of a document. | 4 |
| RF33 | ***Coisas* tab:** relics, notes and documents that were found ([`items.md`](items.md), RF42). | Later (pending: P-10) |
| RF34 | **Translation moment:** a symbol is highlighted in the excerpt, with options to choose from. The right one opens the excerpt. | 4 |
| RF35 | The game has the 6 translation moments below. | 4 (first), Later (the rest) |

### The 6 moments

| # | Place | What the player links | Opens |
| --- | --- | --- | --- |
| 1 | Prologue, documentation center (tutorial) | A symbol to a word noted in the margin of the old documents | The key phrase |
| 2 | Poeira Baixa | A symbol to a word of one of the songs, such as "mar" (under review: P-28) | An excerpt about the home |
| 3 | Fornalha Fria | A symbol to a technical word of the liturgy painted on the machines, such as "começar" | An excerpt of the technical side |
| 4 | Campo das Quilhas | The drawing of the sky, compared with the star map, to "estrela" | An excerpt about the night sky |
| 5 | Earth | The symbol of "o outro lado", after seeing that the Moon always shows the same face | The way to the Archive |
| 6 | The Moon, in the Archive | The author's name, found among the engraved names | The signature |

## Rules

| # | Rule |
| --- | --- |
| RN30 | A translation moment shows 3 or 4 options, which can be words or drawings. |
| RN31 | Every option is something the player has already seen or heard in the game. |
| RN32 | A wrong answer has no penalty: Rember comments that it does not fit, and the player tries again as many times as needed. |
| RN33 | The right answer opens the excerpt and adds the symbol to the *Palavras* tab. |
| RN34 | Once the moment of a place is solved, Rember opens the other excerpts of that group by himself. |
| RN35 | The clue for each moment is always available before it, in the same place, without depending on any optional item or place. The content checker guards this ([`scenes.md`](scenes.md), RN55). |
| RN36 | The word that gave Rember his name stays untranslated until the final part, even after he understands the rest of the song. In the *Palavras* tab, it appears without a meaning (product decision, 2026-12-28). |
| RN37 | A word learned early in an optional place appears in the *Palavras* tab and helps the player recognize it, but never opens an excerpt (pending: P-07). |

## Screens

| Screen | Requirements |
| --- | --- |
| Notebook, with one tab per type | RF30 to RF33 |
| Translation moment, over the open excerpt | RF34 |

## Pending

- **P-07**: what a word learned early does.
- **P-10**: whether the *Coisas* tab appears in the MVP.
