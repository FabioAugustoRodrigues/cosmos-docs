# Workflow

How the work is done in Cosmos. The product owner describes what is needed, approves the plans and checks the result in the running game. Whoever develops, a person or an AI agent, plans, builds, tests and documents. These rules apply equally to both.

## Where each thing lives

The three repositories are cloned **side by side** in the same folder. Each rule is written in **one place only**.

| File | Answers | Changes when |
| --- | --- | --- |
| `cosmos-docs/project.md` | Vision, architecture, systems, glossary | Scope or architecture changes |
| `cosmos-docs/design/<system>.md` | What a system does: requirements, rules, screens | A rule changes |
| `cosmos-docs/design/open-questions.md` | Only the pending decisions | A question is asked or answered |
| `cosmos-docs/instructions/roadmap.md` | What we build, in which order, and where we are | An item ends or the scope changes |
| `cosmos-docs/instructions/backlog.md` | Ideas without a phase | An idea appears, is scheduled or is dropped |
| `cosmos-docs/assets/` | Visual references | A new reference is made |
| `cosmos-frontend/docs/` | How the game is built: structure, content format, tests, commands | An item changes the structure |
| `cosmos-backend/docs/` | How the API is built (after the MVP) | An item changes the structure |
| `<repo>/AGENTS.md` | Mandatory conventions and commands of that repository. Its `CLAUDE.md` contains only `@AGENTS.md` | Rarely |
| `<repo>/README.md` | How to run that repository | The way to run it changes |
| Notion | Story, characters, dialogue, art direction | The creative side changes |

Sources of truth: **the code and its tests** say what the game does; **the specifications** say what it must do; **Notion** says what the story is. They must agree. `git log` records why something changed.

### Text that comes from Notion

Lines, excerpts and descriptions are written and approved in Notion and then copied to the content files of `cosmos-frontend`. If a text needs to change while a scene is being built, change it in both places in the same task.

### Specification header

Every specification starts with the same header:

```
**Product:** Cosmos
**Section:** <area › system>
**Spec version:** <major.minor>
**Date:** <YYYY-MM-DD of the last change>
**Status:** Draft, with pending decisions (see *Pending*) | Confirmed
```

The minor version goes up (`1.0` to `1.1`) whenever a rule changes, and the date is updated. The *Pending* section lists the open questions of the system. The status becomes *Confirmed* when none is left. Older versions stay in git.

### IDs

Ranges and prefixes: [`../project.md`](../project.md#rule-identifiers). The name of each test starts with the ID of the rule it proves: `it('RN32: a wrong answer has no penalty')`.

## Start of every session

1. Read [`roadmap.md`](roadmap.md) and say, in one line, the current phase and the next item.
2. Before touching an area, read its specification and the technical documentation of the repository.
3. A rule marked `(pending: P-NN)` is the current default: build with it and keep it easy to change (one constant, one setting, one function).

## Task cycle

Every task follows the same steps. Talk in Portuguese, in simple language, with concrete examples.

A task is normally **one numbered item** of the roadmap (such as `2.3`) and ends in **one commit** in the repository of the item. Never mix two items in one task unless the product owner asks.

1. **Request.** The product owner says what is needed.
2. **Plan.** Before editing anything, the developer explains what will change, in which files, which rules are involved and what the product owner will be able to see. When the player can see, hear or touch it, the plan also says how it answers ([`../design/game-feel.md`](../design/game-feel.md)). Every assumption that needs a decision becomes a rule marked `(pending: P-NN)` and a question in [`../design/open-questions.md`](../design/open-questions.md).
3. **Approval.** The product owner approves or adjusts. Nothing is edited before that.
4. **Construction.** Code and an automated test for each rule touched.
5. **Checks.** Run the checks listed in the `AGENTS.md` of the repository. Report failures as they are, with the output. A task with a failing check is not done.
6. **Demonstration.** Run the game and tell the product owner what to do to see the result.
7. **Record.** Update the specification if a rule changed, the technical documentation if the structure changed, and mark the item `[x]` in the roadmap. Commit only when the product owner asks.

### Definition of done

An item is done when:

- it works in the running game, or, when it has no screen, what its *Verify* line says was checked;
- every rule it implements has a test (exceptions in [`../project.md`](../project.md), RNF03), and all checks pass;
- the specifications describe exactly what was built;
- the product owner checked it, and the roadmap marks it as done.

### Consistency check

At the start of each phase, and whenever the product owner asks, compare the specifications with the code, the tests and the Notion pages of what was already built. Report each difference in simple language and propose how to fix it. Never fix it silently.

## Changes

### A pending decision is made

1. Find the question in [`../design/open-questions.md`](../design/open-questions.md).
2. Update every rule marked with the ID. If the default was confirmed, just remove the mark. If it changed, rewrite the rule. Update the header of each specification touched.
3. Delete the question.
4. If the rule was already built, list everything affected and present it as a plan.
5. Commit with the origin in the message, such as "product decision, 2027-01-10".

### Something new is needed

1. If it will be built now, it becomes a new item in the **current phase**, with the next free number. Finished phases are not reopened. If not, it goes to a later phase of the MVP or to the [backlog](backlog.md).
2. **The roadmap has no phases beyond the MVP.** Anything outside the prologue goes to the backlog or stays in the specifications as *Later*.
3. Write the rules in the specification, with new IDs, and follow the task cycle.

### Something delivered is wrong

A bug in an item already marked `[x]` is **not** a new item.

1. Follow the task cycle: plan, approval, a test that reproduces the problem, fix, checks.
2. Commit with `fix(...)` citing the original item: `fix(scenes): keep the portrait during long lines (2.3)`.
3. If the fix changes a rule, update the specification.

## Git

- All repositories work directly on **`main`**, with no branches.
- **Never commit or push unless the product owner asks.** When you finish, summarize what changed and ask.
- Conventional Commits in English, citing the item: `feat(scenes): add the dialogue box (2.3)`, `docs(design): add rules for the notebook (3.5)`.
- Code and technical documentation go in the **same commit**. The specification goes in a commit in `cosmos-docs` that cites the same item.
- Marking an item `[x]` is a commit in `cosmos-docs`: `docs(roadmap): complete 1.4`.
