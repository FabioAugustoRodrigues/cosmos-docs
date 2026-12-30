# cosmos-docs

Documentation of **Cosmos**, a 2D narrative game in the style of Undertale, with no combat, a small open world and progress based on knowledge.

This repository says **what** the game does: vision, rules, systems, roadmap and pending decisions. **How** each part is built is in its own repository. The **story** is in Notion.

> **Spoilers:** these documents reveal the whole story, including the endings.

## The three repositories

| Repository | What it has |
| --- | --- |
| [`cosmos-docs`](https://github.com/FabioAugustoRodrigues/cosmos-docs) | This one: what the game does, rules, roadmap, references |
| [`cosmos-frontend`](https://github.com/FabioAugustoRodrigues/cosmos-frontend) | The game: Phaser with TypeScript |
| [`cosmos-backend`](https://github.com/FabioAugustoRodrigues/cosmos-backend) | The API: Python, FastAPI and PostgreSQL. Starts after the MVP |

The documents point to each other with relative paths (`../cosmos-frontend/docs/...`), so the three must be **side by side** in the same folder:

```bash
mkdir cosmos && cd cosmos
git clone https://github.com/FabioAugustoRodrigues/cosmos-docs.git
git clone https://github.com/FabioAugustoRodrigues/cosmos-frontend.git
git clone https://github.com/FabioAugustoRodrigues/cosmos-backend.git
```

To work with an AI agent, open the whole `cosmos/` folder, so that it sees all three. The instructions for agents are in the `AGENTS.md` of each repository.

## Where we are

Phases and next item: [`instructions/roadmap.md`](instructions/roadmap.md).

## Map

| Path | What it answers |
| --- | --- |
| [`project.md`](project.md) | **Read first.** Vision, architecture, systems, glossary, links to the story in Notion |
| [`design/`](design/) | Specifications, one per system |
| [`design/open-questions.md`](design/open-questions.md) | Decisions still pending |
| [`instructions/workflow.md`](instructions/workflow.md) | How we work: task cycle, changes, git |
| [`instructions/roadmap.md`](instructions/roadmap.md) | Phases and items of the MVP |
| [`instructions/backlog.md`](instructions/backlog.md) | Ideas for later |
| [`assets/`](assets/) | Visual references |
| [`AGENTS.md`](AGENTS.md) | Conventions for editing this documentation. `CLAUDE.md` only imports it |

### Specifications

| System | File |
| --- | --- |
| World | [`design/world.md`](design/world.md) |
| Progression | [`design/progression.md`](design/progression.md) |
| Journal | [`design/journal.md`](design/journal.md) |
| Translation and notebook | [`design/translation.md`](design/translation.md) |
| Items | [`design/items.md`](design/items.md) |
| Scenes and content | [`design/scenes.md`](design/scenes.md) |
| Objectives and the game menu | [`design/objectives.md`](design/objectives.md) |
| Save and accounts | [`design/save-and-accounts.md`](design/save-and-accounts.md) |
| Telemetry | [`design/telemetry.md`](design/telemetry.md) |
| Collective memory | [`design/collective-memory.md`](design/collective-memory.md) |
| Art and sound | [`design/art-and-sound.md`](design/art-and-sound.md) |
| Game feel | [`design/game-feel.md`](design/game-feel.md) |
| Visual guide | [`design/visual-guide.md`](design/visual-guide.md) |
