# Specification: Game feel

**Product:** Cosmos
**Section:** Presentation › How the game answers the player
**Spec version:** 1.2
**Date:** 2026-12-30
**Status:** Confirmed

---

## Context and goal

Game feel is what the player feels in the hands at every second: the game notices each key, and the world notices who passes. It makes the player want to touch things, and so it feeds curiosity.

This file applies to **everything new**: a room, an object, a person, a menu, a scene. Whatever the player can do gets its answer in the same item that builds it, and never later as decoration. How places live by themselves is in [`art-and-sound.md`](art-and-sound.md) (RF96, RN130 to RN134).

**Golden rule:** answer at once, small and quiet (RN139).

## Rules

Product decision, 2026-12-30.

| # | Rule |
| --- | --- |
| RN160 | **At once.** The answer starts in the same moment as the key, before any text, light or scene that comes after it. |
| RN161 | **Never in the way.** A movement of the interface takes less than 0.2 seconds, and the player never waits for it to end. Pressing the key again always works. |
| RN162 | **Small.** Things move only a few pixels, always whole ones, and get still again. They move in the way of their material: clay shakes on its base, a rope moves in the middle, cloth takes the wind. |
| RN163 | **Quiet.** What is heard often, such as steps, is lower than everything else. A sound that repeats has more than one version or changes a little, and never sounds the same twice in a row. |
| RN164 | **In tune.** Every sound that is a note uses the scale of the glints and of the music of the place (RN137). |
| RN165 | **With a cause, and once.** Something moves because Rember touched it or passed close. It answers once each time he comes, and what a scene has hidden stays quiet. |
| RN166 | **Rember obeys.** He moves in the same moment as the key, has a little weight when he starts and stops, and never slides. He does not shake on the screen, and stays in the middle (RF07). |
| RN167 | **Never:** a screen that shakes or flashes, showers of particles, points, numbers that go up, or a sound of error. |
| RN168 | **Only what is new.** The strongest answers are for discoveries and objectives (RN121, RF145). A normal action never looks or sounds more important than them. |

## What answers today

| The player... | Answer |
| --- | --- |
| Walks | A step on dust or on the floor of a house, and a little dust outside. Kípi floats and makes no sound |
| Presses the key close to something | A small star and a short note |
| Reads | The box comes in and goes out with a short movement, a new page makes the sound of a leaf, and each person has a voice |
| Listens | Whoever starts to speak jumps a little. Kípi leans to the listener |
| Touches a pot | It shakes and knocks. The smaller, the higher |
| Comes close to the guide rope or to the flutes | The rope moves, and the flutes give a note |
| Comes close to a cloth or to a creature of the dust | The cloth shakes, and the creature hides |
| Gets a new objective | Its name appears large with two notes, and its star flies to the corner |
| Enters a new part of a place | A quiet pencil: Rember draws it on his map |
| Opens the map | What is new draws itself from left to right in less than half a second, with the pencil. Nobody waits for it |
| Opens the menu or changes the tab | A short movement and short notes |

## Checklist

For every item that the player can see, hear or touch:

- [ ] Every key and every action has an answer, and it starts at once (RN160)
- [ ] The player never waits for a movement to end (RN161)
- [ ] What Rember can touch or pass close to in the new place was thought of: it answers, or there is a reason for it to be still (RN162, RN165)
- [ ] After hearing it twenty times in a row, it does not tire (RN163)
- [ ] The notes match the music of the place (RN164)
- [ ] Nothing from RN167 is there, and discoveries are still the strongest answer (RN168)
- [ ] The product owner played it and approved how it feels and sounds
