# Cosmos

Master document of the project. Read this first.

---

## 1. Vision

Cosmos is a 2D game in the style of Undertale, with **no combat**, that runs in the browser. The player is Rember, an archaeologist obsessed with dead languages, who finds a journal written in an alphabet nobody knows. Reading it leads him to the origin of humanity.

- **Progress is knowledge**, as in Outer Wilds. The player advances because they understood something, not because a character became stronger.
- **The world is small and open**, close in size to A Short Hike.
- **Translation is the main mechanic**, a lighter version of Chants of Sennaar and Heaven's Vault. The player should feel they discovered the meaning, without facing a hard puzzle.
- **Curiosity is the fuel.** The player explores because they expect to find answers.

| Measure | Target |
| --- | --- |
| Main mission | 2 to 3 hours |
| Finding everything | 4 to 5 hours |
| Prologue | 20 to 25 minutes |

### The MVP

The MVP is the **prologue**: 6 linear scenes, playable from start to end in the browser, saved in the browser and tested by a small closed group. It has no login, no API and no telemetry (product decision, 2026-12-28).

The [roadmap](instructions/roadmap.md) ends at the MVP on purpose: what we learn from it decides how the rest is planned.

### After the MVP

The direction is already decided, but it has no phases or items yet. In order:

1. The backend: login, progress in the database, telemetry and the first dashboards.
2. One complete destination, Poeira Baixa, to test the cycle of clue, translation and revelation.
3. The rest of the open world: the other destinations, the optional places, the relics and the revelations.
4. The final part: Mars, Earth, the Moon, Querna, the endings, the epilogue and the collective memory.
5. Finishing and public release.

The specifications already describe these parts, so that the MVP is built in the right direction. In their tables, the *Phase* column says **Later** for everything outside the MVP.

---

## 2. Architecture

Three repositories, cloned **side by side** in the same folder:

| Repository | Role | Stack |
| --- | --- | --- |
| `cosmos-docs` | This one: what the game does, rules, roadmap, references | Markdown |
| `cosmos-frontend` | The game, its rules and its content | Phaser, TypeScript, YAML content, Tiled maps |
| `cosmos-backend` | The API: accounts, saved progress, events and statistics (after the MVP) | Python, FastAPI, PostgreSQL, Docker |

### Hexagonal architecture

It applies to both the frontend and the backend. The **core** holds the rules and depends on no tool. Everything external (screen, database, API, browser) connects to the core through **ports** and **adapters**, and can be replaced without touching the core.

```
                         cosmos-frontend
  ┌────────────────────────────────────────────────────────┐
  │  Phaser: screen, sound, controls, movement,            │
  │  collision, animation, camera                          │
  │                        │                               │
  │                        ▼                               │
  │  Core: destinations, revelations, excerpts, symbols,   │
  │  items, scenes, choices                                │
  │      │                 │                  │            │
  │  read content     save progress       send events      │
  └──────┼─────────────────┼──────────────────┼────────────┘
         ▼                 ▼                  ▼
    JSON content     browser │ API       nothing │ API
                                   │
                                   ▼
                         cosmos-backend (after the MVP)
                    Core: accounts, progress, events, statistics
                                   │
                                   ▼
                              PostgreSQL ──> Grafana
```

### Who decides what

- **The rules of the game live in the frontend core.** Phaser shows the result and reports what the player did; it decides nothing about the story.
- **The backend does not run the rules of the game again.** It has its own core and only checks the format of what arrives.
- **The frontend core has four ports:** read content, save progress, send events and show the scenes.
- **In the MVP**, progress is saved by the browser adapter and events go to an adapter that does nothing. Connecting the backend later means adding adapters, not changing rules.
- **Content is data, not code.** Everything the player reads is in YAML files in `cosmos-frontend`, converted to JSON when the game is built ([`design/scenes.md`](design/scenes.md)).

Technical detail of each side: `../cosmos-frontend/docs/` and `../cosmos-backend/docs/`.

---

## 3. Systems

Each system has its own specification in `design/`.

| System | What it covers | Specification | In the MVP |
| --- | --- | --- | --- |
| World | Places, star map, travel, clues, maps | [`design/world.md`](design/world.md) | The prologue places |
| Progression | Destinations, revelations, confrontation, endings | [`design/progression.md`](design/progression.md) | The linear prologue |
| Journal | The 16 excerpts and when each one can be read | [`design/journal.md`](design/journal.md) | 2 excerpts readable |
| Translation | Linking symbols to words, the notebook | [`design/translation.md`](design/translation.md) | The first moment |
| Items | Item types and relics | [`design/items.md`](design/items.md) | No |
| Scenes | Scenes, dialogue, interaction, content files | [`design/scenes.md`](design/scenes.md) | Yes |
| Objectives | What to do now, what was done, discoveries, the game menu | [`design/objectives.md`](design/objectives.md) | Yes |
| Save and accounts | Saved progress and login | [`design/save-and-accounts.md`](design/save-and-accounts.md) | Browser save |
| Telemetry | Game events and dashboards | [`design/telemetry.md`](design/telemetry.md) | No |
| Collective memory | Statistics of all players | [`design/collective-memory.md`](design/collective-memory.md) | No |
| Art and sound | Visual and sound rules | [`design/art-and-sound.md`](design/art-and-sound.md) | Yes |
| Game feel | How the game answers each action of the player | [`design/game-feel.md`](design/game-feel.md) | Yes |
| Visual guide | Shapes, materials and objects of each place | [`design/visual-guide.md`](design/visual-guide.md) | The prologue places |

### Rule identifiers

Requirements and rules have stable IDs, used in the specifications, in the roadmap and **in the name of every test**: `it('RN32: a wrong answer has no penalty')`.

| Prefix | What it is |
| --- | --- |
| `RF` | Functional requirement: what the game does |
| `RN` | Rule: the condition that must hold |
| `RNF` | Non-functional requirement (section 4) |
| `P` | Open question ([`design/open-questions.md`](design/open-questions.md)) |
| `BL` | Backlog item ([`instructions/backlog.md`](instructions/backlog.md)) |

Each system has its own range of `RF` and `RN`:

| System | Range |
| --- | --- |
| World | 01 to 09 |
| Progression | 10 to 19 |
| Journal | 20 to 29 |
| Translation | 30 to 39 |
| Items | 40 to 49 |
| Scenes | 50 to 59, 110 to 129 |
| Save and accounts | 60 to 69 |
| Telemetry | 70 to 79 |
| Collective memory | 80 to 89 |
| Art and sound | 90 to 99, 130 to 139 |
| Visual guide | 100 to 109 |
| Objectives | 140 to 159 |
| Game feel | 160 to 169 |

A new system, or a system that runs out of numbers, takes the next free block of ten, starting at 170. A removed ID is never reused.

---

## 4. Non-functional requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RNF01 | **Independent core:** the core imports nothing from Phaser, the browser or the network. An automated check guards this. | 1 |
| RNF02 | **Replaceable adapters:** each port has a test version, so the rules are tested without a screen, a browser or an API. | 1 |
| RNF03 | **Tested rules:** every rule built has an automated test with its ID in the name. Rules about art and sound, which a test cannot judge, are checked by the product owner. | 1 |
| RNF04 | **Automatic checks:** every change runs the tests, the content checker and the build on GitHub Actions. If one fails, the change is not published. | 1 |
| RNF05 | **Language:** released in Portuguese and ready for translation. Every text the player sees is in content files separated by language, never in the code. | 1 |
| RNF06 | **Platform:** runs in the browser, with nothing to install. The MVP is for computers only, in the current versions of Chrome, Edge, Firefox and Safari. Keys: arrows or WASD to walk, Space to interact and to advance the dialogue, Esc to open the menu, and one key to open the notebook (product decisions, 2026-12-28 and 2026-12-29). | 1 |
| RNF07 | **Safe progress:** a failure while saving never destroys the previous save. | 2 |
| RNF08 | **Loading:** a room loads in less than 2 seconds. | 2 |
| RNF09 | **Privacy:** telemetry carries no personal data ([`design/telemetry.md`](design/telemetry.md)). | Later |
| RNF10 | **Simple environment:** one command starts the API and the database, in separate containers. | Later |
| RNF11 | **Backup:** the database has backup copies (pending: P-22). | Later |

---

## 5. External services and tools

| Service or tool | Used for | When | Decision |
| --- | --- | --- | --- |
| GitHub Actions | Tests, content checker and build | Phase 1 | Decided |
| Tiled | Maps | Phase 2 | Decided |
| AI image generation | MVP art | Phase 2 | Decided ([`design/art-and-sound.md`](design/art-and-sound.md)) |
| Hosting | The closed test, then the full game | Phase 5 | Our own server (VPS); which one is pending (P-22) |
| Google login | Accounts | Later | Decided |
| Email delivery | Password recovery | Later | Pending (P-13) |
| Grafana | Telemetry dashboards | Later | Decided |

---

## 6. Phases

The MVP is built in 5 phases, and each one ends with something that can be seen working: foundation, in the dark, the capsule, the first translation, the MVP online.

Items and progress: [`instructions/roadmap.md`](instructions/roadmap.md).

---

## 7. Glossary

Names in Portuguese are proper names and are never translated.

| Term | Meaning |
| --- | --- |
| **Rember** | The protagonist, an archaeologist from Poeira Baixa |
| **Kípi** | Rember's companion, a small being of light between two shells. She is afraid of the dark. She stays at home when he travels |
| **Seiva** | Rember's grandmother. Not in the prologue. The rest of her story is under review (P-28, P-29) |
| **Única** | The translator, a former colleague of Rember |
| **Próxi** | The agent of the Empire who watches Rember |
| **Míro** | The heir of Sevrin |
| **Sevrin IX** | The antagonist, ruler of the galaxy |
| **Rut** | Sevrin's title. The people call him Emperor |
| **Ada** | The author of the journal. The player only learns the name at the end |
| **Journal** | The text found in the capsule, divided into 16 excerpts |
| **Excerpt** | One of the 16 parts of the journal |
| **Symbol** | A sign of the original alphabet that the player links to a word |
| **Original language** | The language of the journal, spoken on Earth |
| **Key** | What a destination teaches, which makes a group of excerpts readable |
| **Translation moment** | One of the 6 times the player links a symbol with their own hands |
| **Notebook** | Rember's notebook: journal, words and things. It is also the inventory |
| **Destination** | One of the three mandatory places of the open world |
| **Optional place** | A place that is not needed to finish the game |
| **Clue** | What makes a place appear on the star map |
| **Revelation** | A story moment triggered by the number of finished destinations |
| **Relic** | An object from Earth or from the Exodus |
| **Archive** (*Arquivo*) | Where the memory of humanity was stored, on the far side of the Moon |
| **Exodus** (*Êxodo*) | The flight from Earth |
| **Return** (*Retorno*) | The planned date for giving the memory back to humanity |
| **Second Flame** (*Segunda Chama*) | The era that built the energy machines nobody understands anymore |
| **The Crisis** (*Crise dos Mundos*) | The energy crisis happening during the game |
| **Memory Reform** (*Reforma da Memória*) | Sevrin's plan to close the archives |
| **Room** | One screen or connected area of a place, made as one map |
| **Collective memory** (*Memória coletiva*) | Statistics of all players shown inside the game |

---

## 8. Documentation map

| Path | What it answers |
| --- | --- |
| `project.md` | This file: vision, architecture, systems, glossary |
| `design/` | What each system does, one file per system. `design/open-questions.md` holds the pending decisions |
| `instructions/` | How we work (`workflow.md`), what we build and in which order (`roadmap.md`), ideas for later (`backlog.md`) |
| `assets/` | Visual references |
| `README.md` | What each repository is and how to clone them |
| `AGENTS.md` | Mandatory conventions (`CLAUDE.md` only imports it) |
| `../cosmos-frontend/docs/` | Technical documentation of the game |
| `../cosmos-backend/docs/` | Technical documentation of the API |

---

## 9. Sources in Notion

Notion holds the creative side, in Portuguese: story, world, characters, dialogue and art direction. It is the source of truth for all of that. This repository is the source of truth for how the game works.

| Page | What it holds |
| --- | --- |
| [Lore](https://app.notion.com/p/3952052a266d80f98c9dd59872de06a3) | Index of the whole story |
| [História](https://app.notion.com/p/27b2052a266d80ef958adfaf38a964a2) | The complete plot |
| [Estrutura da História](https://app.notion.com/p/4302052a266d81879c8bf77978f353b0) | How the plot is lived by the player |
| [Prólogo](https://app.notion.com/p/4432052a266d814583cef67c0e2ccf53) | The script of the 6 scenes, with the approved lines |
| [Terra](https://app.notion.com/p/27b2052a266d80ea8cdbf1667c1b9ab1) | Earth, the Archive, Ada, the original language and how names work |
| [Direção de Arte](https://app.notion.com/p/3bd2052a266d8027b2ebf6310005aa31) | Mood, materials, characters and environments |
| [Guia Visual](https://app.notion.com/p/4442052a266d8192a2ebc016cd6b5e9d) | Why each place and its objects look the way they do |
| [Pendências da Lore](https://app.notion.com/p/42f2052a266d81049bb7e1ac9b88c0ff) | Open points of the story |
