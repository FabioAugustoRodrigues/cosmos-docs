# Open questions

Decisions still pending. This file holds **only the questions**: the rules they affect are in the specifications, marked with `(pending: P-NN)`, and those files are the source of truth.

When a question is answered:

1. Update the rules marked with the ID and remove the mark.
2. Delete the question from this file.
3. Commit with the origin in the message, for example: `docs(design): apply answer to P-11 (product decision, 2027-01-10)`.

IDs are never reused. A new question takes the next free number: **P-38**. The goal is an empty file.

Open points of the story alone (names, eras, geography) are in Notion: [Pendências da Lore](https://app.notion.com/p/42f2052a266d81049bb7e1ac9b88c0ff).

## Needed for the MVP

In the order they are needed.

- **P-09: How is time measured in daily life?** The content checker needs a list of forbidden words, and the lines need an alternative.
  Proposal: until this is decided, no line uses weekdays, weeks, hours or minutes, and the checker blocks these words.
  Affects: [`scenes.md`](scenes.md) RN52. Blocks: nothing, with the proposal.
- **P-08: Which name does the dialogue box show for people Rember does not know?** Míro leaves the documentation center without saying his name, but the script labels his lines "MÍRO". The same question applies to the head of the excavation, who has no name yet.
  Proposal: a description in Portuguese, such as "JOVEM" for Míro and "CHEFE" for the head of the excavation.
  Affects: [`scenes.md`](scenes.md) RN53. Blocks: items 3.4 and 4.5.
- **P-05: Which excerpts are damaged?** The notebook shows stains since scene 4. If a damaged excerpt belonged to another group, Campo das Quilhas would become a requirement for it, and the free order would break.
  Proposal: only excerpts of the Campo das Quilhas group.
  Affects: [`journal.md`](journal.md) RN26. Blocks: item 3.5.
- **P-19: What does the documentation center look like?** Direção de Arte describes a control room made of old TVs. The prologue script describes an old and solemn building, almost empty.
  Proposal: a solemn building in ivory and gold, with a few old TVs at the counter.
  Affects: [`art-and-sound.md`](art-and-sound.md). Blocks: item 4.2.
- **P-10: Does the *Coisas* tab appear in the MVP?** The prologue has no relic to collect, but Rember copies the documents of the center, and found documents belong in this tab.
  Proposal: leave the tab out of the MVP.
  Affects: [`translation.md`](translation.md) RF33. Blocks: item 4.3.
- **P-23: Where do the songs come from?** Includes the main theme.
  Options: AI generation, free libraries, a hired composer. Until this is decided, the music is temporary and made with code, like the current sounds (product decision, 2026-12-30).
  Affects: [`art-and-sound.md`](art-and-sound.md) RF94, RN97. Blocks: item 5.2.
- **P-22: Which server (VPS), and how is the game published?** Includes the web server and, after the MVP, the database backups.
  Proposal: choose when phase 4 ends. The MVP only needs to serve files, so a small server is enough.
  Affects: [`../project.md`](../project.md) RNF11 and section 5. Blocks: item 5.4.
- **P-25: How does the closed test work?** Who takes part, how access is restricted and how we record what the players say.
  Proposal: 5 to 10 people, a link with a password, watching some of them play and a short form at the end.
  Affects: [`../instructions/roadmap.md`](../instructions/roadmap.md). Blocks: items 5.4 and 5.5.
- **P-34: Which colors do the other blue places use?** The dust of Poeira Baixa is now cyan that leans to blue. Margem Fria (dust blue), Rember's ship and the Moon (electric teal) are too close to it.
  Proposal: a pale, icy blue, almost white, for Margem Fria, and another color for the ship, chosen with its sheet.
  Affects: [`art-and-sound.md`](art-and-sound.md) RN91. Blocks: 3.1 (the ship) and 3.4 (Margem Fria).

## Story and progression, after the MVP

- **P-28: Who sings the song, and when?** Seiva left the prologue (product decision, 2026-12-29), and the song waits for the return to Poeira Baixa. People starting to sing together was refused, because it is a cliché.
  Affects: [`progression.md`](progression.md) RF16, [`translation.md`](translation.md), [`items.md`](items.md) RN45. Blocks: Poeira Baixa.
- **P-29: Who prefers not to know the truth?** It was Seiva, in the scene that ends Poeira Baixa. The clue about the hermit was also hers.
  Affects: [`progression.md`](progression.md) RN13, [`world.md`](world.md). Blocks: Poeira Baixa.
- **P-30: Who made Kípi, and is she the only one?** She comes from the Second Flame, and Rember found her broken and mended her.
  Affects: [`visual-guide.md`](visual-guide.md). Blocks: nothing in the MVP.
- **P-31: Why does the light of Kípi not go out in a blackout?** Everything else from the Second Flame does.
  Affects: [`visual-guide.md`](visual-guide.md). Blocks: nothing in the MVP.
- **P-32: Why does one slit of the column shine after Rember leaves?** It shines behind Kípi, and only the player sees it, at the end of scene 1.
  Affects: [`scenes.md`](scenes.md), scene 1. Blocks: nothing in the MVP.
- **P-33: Why did a whole house of Poeira Baixa go dark?** Four people lived there. Kípi counts its three windows every night, and nobody says what happened.
  Affects: [`visual-guide.md`](visual-guide.md), scene 1. Blocks: nothing in the MVP.
- **P-36: What was the giant ring of Poeira Baixa?** A broken ring of the Second Flame, far on the horizon, out of reach. Nobody speaks about it, and it has no light.
  Affects: [`visual-guide.md`](visual-guide.md), scene 1. Blocks: nothing in the MVP.

- **P-37: What are the little creatures of the dust called?** They live in the ground of Poeira Baixa, look at whoever passes and hide when someone is close. Nobody speaks about them in the prologue.
  Affects: [`visual-guide.md`](visual-guide.md), the texts of any scene that speaks about them. Blocks: nothing in the MVP.

- **P-01: What finishes a destination?** Revelations count finished destinations, so this must be exact.
  Proposal: solving its translation moment, which opens the four excerpts.
  Affects: [`progression.md`](progression.md) RN10. Blocks: Poeira Baixa.
- **P-02: When does Míro intercept Rember?** The story says it is right after Rember finds where Earth is, but the player also needs a chance to finish the optional places.
  Proposal: only when the player decides to leave for the final part, after the warning.
  Affects: [`progression.md`](progression.md) RN12, RN14. Blocks: the final part.
- **P-03: What do the arguments change in the confrontation?** Giving in is always available. Do the other two endings depend on arguments, or do arguments only change the conversation?
  Proposal: the three endings are always available, and the arguments change what Sevrin and Rember say.
  Affects: [`progression.md`](progression.md) RN16. Blocks: the final part.
- **P-04: Where does Próxi say the word from the notebook, and which word?** It depends on which two destinations were finished.
  Proposal: in a call or visit to the ship, using a word from the last finished destination.
  Affects: [`progression.md`](progression.md) RN12. Blocks: the open world.
- **P-06: What is the complete list of items?** The target is 20 to 30, and only the 10 relics are defined. It must also say whether the chess piece of Rember's house can be collected or only examined.
  Affects: [`items.md`](items.md). Blocks: the open world.
- **P-07: What does a word learned early in an optional place do?** The hermit's notes give one or two words ahead of time, but optional places give no translation key.
  Proposal: the word appears in the *Palavras* tab and helps the player recognize the right option, but opens nothing.
  Affects: [`translation.md`](translation.md) RN37. Blocks: Pedra do Eremita.

## Accounts and data, after the MVP

- **P-12: What happens to the browser progress when the player logs in?**
  Proposal: if the account has no progress, the browser progress goes to it. If both have progress, the player chooses which one to keep.
  Affects: [`save-and-accounts.md`](save-and-accounts.md). Blocks: login.
- **P-13: How does the player recover a password?** It needs an email delivery service.
  Options: hire a service, or start with Google login only.
  Affects: [`save-and-accounts.md`](save-and-accounts.md) RF62. Blocks: login.
- **P-14: How does the player delete the account?** An account holds personal data (the email).
  Proposal: a button that deletes the account and the saved progress.
  Affects: [`save-and-accounts.md`](save-and-accounts.md). Blocks: login.
- **P-15: What does the LGPD require from telemetry?** If the anonymous code can be linked to an account, it may count as personal data, which conflicts with a table where nothing is deleted. We must also know whether a notice is enough or whether the player must be able to refuse.
  Proposal: the code is never linked to the account. Confirm with a reliable legal source before building.
  Affects: [`telemetry.md`](telemetry.md) RN71, RN72, RF73. Blocks: telemetry.
- **P-16: Where does the collective memory appear, and from how many players on?**
  Proposal: decide with real data, after the telemetry is working.
  Affects: [`collective-memory.md`](collective-memory.md). Blocks: the collective memory.

## Art, after the MVP

- **P-17: Which main color does each optional place use?** Pedra do Eremita, Posto da Fila, Feira dos Cascos and Lua da Unificação are not in the table.
  Affects: [`art-and-sound.md`](art-and-sound.md) RN91. Blocks: the optional places.
- **P-18: What is the exact pink of Jardim Alto, and what color are its plants?** Its gardens are lush, but green is reserved for Earth.
  Proposal: pink flowers with silver and ivory leaves.
  Affects: [`art-and-sound.md`](art-and-sound.md) RN91, RN92. Blocks: Jardim Alto.
