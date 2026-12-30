# AGENTS.md

Instructions for anyone working on this documentation, person or AI agent (Claude Code, Codex, Cursor, Copilot and others). `CLAUDE.md` only imports this file: the rules live here.

This is the documentation of **Cosmos**, a 2D narrative game with no combat, where the player progresses by knowledge. There is no code here. The game (`../cosmos-frontend`) and the API (`../cosmos-backend`) are separate repositories, cloned next to this one.

Read [`project.md`](project.md) first and follow [`instructions/workflow.md`](instructions/workflow.md): it applies to all three repositories.

## Non-negotiable rules

1. **One rule, one place.** Each rule is written in a single specification. Other files point to it; they do not repeat or summarize it.
2. **What here, how there.** This repository says what the game does. File structure, algorithms, tables and exact API formats belong to the technical documentation of the frontend or the backend.
3. **The story stays in Notion.** Lore, characters, dialogue and the prologue script are not copied here. When a specification needs them, it links to the Notion page ([`project.md`](project.md#9-sources-in-notion)).
4. **Stable IDs.** `RF`, `RN`, `RNF`, `P` and `BL` are never reused. A new ID takes the next free number of its range.
5. **Assume nothing.** What is not decided becomes a rule marked `(pending: P-NN)` with the proposed default, and a question in [`design/open-questions.md`](design/open-questions.md).
6. **Header up to date.** When a rule changes, raise the minor version and the date of the specification ([`instructions/workflow.md`](instructions/workflow.md), *Specification header*).
7. **No drawing without its sheet.** Before making or changing any image, map or visual object, read and follow [`design/visual-guide.md`](design/visual-guide.md) (RN106, RN107).
8. **Everything the player does gets an answer.** Before planning or building anything that the player sees, hears or touches, read and follow [`design/game-feel.md`](design/game-feel.md), including its checklist (RN139).
9. **Relative paths** between repositories (`../cosmos-frontend/...`), never absolute.

## Language

- Everything in the project is in **English**: file names, documents, code, comments and commits.
- Only the **game content** is in Portuguese: dialogue, journal excerpts, item descriptions and every interface text the player sees.
- Proper names of the game stay as they are in Notion: Poeira Baixa, Fornalha Fria, Kípi, Rember.
- Names follow two layers. Things of the present have descriptive names in Portuguese (Poeira Baixa). Things that are ancient, sacred or belong to power have fossil names, a worn technical word from Earth (Querna, Rut, Sevrin). Never invent a name without approval.
- Conversation with the product owner is in Portuguese.

## Writing

- Simple and direct sentences, with no unnecessary text.
- Never use a dash (long or short) or a hyphen as a separator inside sentences. Use a comma, a colon, parentheses or a new sentence.

## Where things are

| If you will touch... | Read and update |
| --- | --- |
| Vision, scope, architecture, glossary | [`project.md`](project.md) |
| A rule of a system | `design/<system>.md` (list in [`README.md`](README.md#specifications)) |
| Any image, map or visual object | [`design/visual-guide.md`](design/visual-guide.md) and [`design/art-and-sound.md`](design/art-and-sound.md) |
| Anything the player does, sees move or hears: rooms, objects, people, menus, scenes | [`design/game-feel.md`](design/game-feel.md) |
| Something undecided | [`design/open-questions.md`](design/open-questions.md) |
| Phase, item, progress | [`instructions/roadmap.md`](instructions/roadmap.md) |
| An idea for later | [`instructions/backlog.md`](instructions/backlog.md) |
| How we work, git | [`instructions/workflow.md`](instructions/workflow.md) |

## Git

- Work directly on **`main`**, with no branches.
- **Never commit or push unless the user asks.** When you finish, summarize what changed and ask.
- Conventional Commits in English, citing the roadmap item when there is one: `docs(design): add rules for the notebook (3.5)`, `docs(roadmap): complete 1.4`.
