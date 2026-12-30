# Roadmap

**Now:** phase 2 (in the dark). Item 2.15 is in progress: its silent test is done with the new village of 2.20, with 2.21, and with the clear objective and the map of 2.22 and 2.23, because how the game answers changes the will to explore (product decision, 2026-12-30). The music of Poeira Baixa moved from 5.2 to 2.17, because it helps the first impression (product decision, 2026-12-30). The phase also needs its final check: someone who has never seen the game plays scene 1 without help. **Next item:** 3.1, after this check. Item 2.12 was done before 2.11 so that the village is already built with objectives (product decision, 2026-12-29). Scene 1 changed after it was done: Kípi took the place of Seiva, and the song left the prologue (product decision, 2026-12-29). Item 2.9 was done before 2.2 because the size of people and doors affects walking and collision (product decision, 2026-12-28). Phase 1 was completed on 2026-12-28: the game opens with one command, the checks are green and a text from a YAML file appears on the screen. RN56 moved from 1.5 to 2.7, where the first song enters the game.

This roadmap covers **only the MVP**, the playable prologue. There are no phases beyond it on purpose: the closed test decides how the rest is planned ([`../project.md`](../project.md#the-mvp)). Product decision, 2026-12-28: the backend is not part of the MVP.

| Phase | Goal | Ends with | Status | Progress |
| --- | --- | --- | --- | --- |
| 1 | Foundation | The project running and the checks green | done | 5/5 |
| 2 | In the dark | Scene 1 playable | in progress | 23/25 |
| 3 | The capsule | Scenes 1 to 4 playable | to do | 0/6 |
| 4 | The first translation | The whole prologue playable | to do | 0/5 |
| 5 | The MVP online | Other people playing | to do | 0/5 |

Status: `to do`, `in progress`, `blocked`, `done`.

## How items work

- Each item belongs to **one repository**, shown in brackets, and is **one task** of the task cycle ([`workflow.md`](workflow.md)).
- Items are built in order. *Depends on* points out what must be ready first.
- An item includes the automated tests of every rule it implements.
- **Verify** says what the product owner can see or do when the item ends.
- *Pending: P-NN* means the item waits for a decision, or is built with the proposed default ([`../design/open-questions.md`](../design/open-questions.md)).
- Mark the item `[x]` when it meets the *definition of done*, and update the table and the **Now** line. A phase is `done` when all its items are `[x]` and its **Ready when** was checked.
- An item can be split when planning shows it is too big. Items are only renumbered before their phase starts. A new item takes the next free number of its phase.
- Changing the order, skipping or postponing an item needs the product owner's approval, with the reason recorded here.

## Phase 1: Foundation

Goal: the documentation and the game project standing, with tests and automatic checks.

- [x] **1.1 [docs] The `cosmos-docs` repository:** vision, specifications, open questions, roadmap, backlog and workflow. *Verify:* read and approved by the product owner.
- [x] **1.2 [frontend] Phaser project with TypeScript**, with code checks and automated tests, plus `AGENTS.md`, `CLAUDE.md`, `README.md` and `docs/` (RNF06). *Verify:* one command opens the game in the browser with an empty screen of 640 × 360.
- [x] **1.3 [frontend] GitHub Actions:** code checks, tests and build on every change (RNF04). *Depends on 1.2.* *Verify:* the check is green on GitHub.
- [x] **1.4 [frontend] Empty core with its three ports:** read content, save progress and send events, each one with a test version, and a check that stops the core from importing Phaser (RNF01 to RNF03). *Depends on 1.2.* *Verify:* importing Phaser inside the core makes the check fail.
- [x] **1.5 [frontend] Content in YAML**, converted to JSON and separated by language, with the first version of the checker (RF56, RF57, RN50 to RN52, RN55, RNF05; pending: P-09). *Depends on 1.3, 1.4.* *Verify:* a line with a weekday makes the check fail on GitHub.

**Ready when:** the game opens with one command, the checks are green and a text from a YAML file appears on the screen.

## Phase 2: In the dark

Goal: scene 1, in Rember's house, playable from start to end.

- [x] **2.1 [frontend] Room from Tiled on the screen**, with special points linked to the content (RF02, RF90, RN07 to RN09). *Depends on 1.5.* *Verify:* a test room, made in Tiled, appears in the game.
- [x] **2.2 [frontend] Rember walks**, collides with walls and is followed by the camera (RF01, RF07, RNF06). *Depends on 2.1.* *Verify:* walk around the test room and pass through a door.
- [x] **2.3 [frontend] Dialogue box** with name, portrait, text letter by letter and the character's sound (RF51, RF91, RF93, RF95, RN58, RN59). *Depends on 1.5.* *Verify:* read a conversation between two characters.
- [x] **2.4 [frontend] Scene engine:** runs a scene step by step from the content, with conditions (RF50, RF53, RN110 to RN112). *Depends on 2.2, 2.3.* *Verify:* a small test scene with lines, movement and a sound.
- [x] **2.5 [frontend] Interaction** with people and objects (RF52, RN54, RN113, RN114). *Depends on 2.4.* *Verify:* talk to a person and examine an object, in any order.
- [x] **2.6 [frontend] Art of scene 1:** the house, Rember, Seiva (replaced by Kípi in 2.10), their portraits and the light filters (RF92, RF102, RN90 to RN99, RN100 to RN109). *Depends on 2.1, 2.9.* *Verify:* the product owner approves the images inside the game.
- [x] **2.7 [frontend] Scene 1, the song**, with the approved lines and its tutorials (RF54, RF55, RN56). *Depends on 2.5, 2.6.* *Verify:* play from the blackout to Rember leaving.
- [x] **2.8 [frontend] Save in the browser** and continue (RF60, RF61, RN60, RN62 to RN64, RN66 to RN69, RNF07, RNF08). *Depends on 2.4.* *Verify:* close the browser in the middle of the scene, open it again and continue.
- [x] **2.9 [docs] Visual guide:** general rules for shapes and objects, and the sheet of Poeira Baixa, here and in Notion (RF100, RF101, RN100 to RN108). *Depends on 2.1.* *Verify:* the product owner approves the guide and the Notion page.
- [x] **2.10 [frontend] Kípi and the new scene 1, inside the house:** the companion, the carried candle, the search and the message (RF55, RF59, RN122 to RN124). *Depends on 2.7.* *Verify:* play from the radio to the slit that shines in the empty house.
- [x] **2.11 [frontend] The village outside:** the start of scene 1, where the player learns to walk and the people go home before the dust rises, after the sheet of the village is approved (RF55, RF59, RF96, RN106, RN131). *Depends on 2.10.* *Verify:* walk home with Kípi, enter the house and go on with the scene.
- [x] **2.12 [frontend] Objectives and the game menu:** the sign of the current objective, the moment it is completed, the menu with completed objectives and discoveries, and the approved texts of scene 1 (RF140 to RF143, RN140 to RN147, RN149). *Depends on 2.8, 2.10.* *Verify:* play scene 1 and always see what to do, open the menu with Esc, then close the browser and find the same objectives when continuing.
- [x] **2.13 [frontend] The colors of scene 1:** the village, the house, the people and the portraits in color, and a blackout that takes the color away (RN90 to RN93, RN136). *Depends on 2.11.* *Verify:* the product owner approves the colors inside the game.
- [x] **2.14 [frontend] A calmer village:** fewer objects, Rember always in the middle of the screen, and a walk before the village (RF07, RF96). *Depends on 2.13.* *Verify:* start the game, walk to the village and always find Rember at once.
- [ ] **2.15 [frontend] A village that calls the player:** glints on what was not seen yet and the reward for seeing it, the first secret, the way along the square, a first conversation that starts alone and an objective without a box, after a tester went straight home (RF145, RN113, RN126, RN127, RN150 to RN152). *Depends on 2.14.* *Verify:* someone new plays in silence and finds at least 4 of the 8 discoveries of the village.
- [x] **2.16 [frontend] Rember's office:** the library, the work table, the mended pot and the labels, with the knight as the only thing he cannot name (RF52, RN101, RN106). *Depends on 2.15.* *Verify:* look at each thing alone and with Kípi, and the product owner approves the office inside the game.
- [x] **2.17 [frontend] Music of Poeira Baixa**, in a temporary version, in the village and in the house, and its silence in the blackout (RF94, RN97, RN98, RN130). *Depends on 2.10, 2.11.* *Verify:* the product owner hears a sample and approves it, then plays scene 1 from start to end and approves when the music comes in and goes out.
- [x] **2.18 [frontend] Kípi stays at home:** the new end of scene 1, with the goodbye at the door, the slit that shines behind her and the way through the dark village, alone with the candle (RF55, RN128, RN136). *Depends on 2.10, 2.11.* *Verify:* leave the house alone, see the slit shine without Kípi seeing it, and cross the village to where the game started.
- [x] **2.19 [frontend] A village with levels, a sky and a ruin:** two levels with walls and stairs, houses that are all different and belong to the ground, the sky beyond the edge, and the ring of the Second Flame (RF96, RN106, RN131, RN136; pending: P-36). *Depends on 2.18.* *Verify:* walk home, see the sky and the ruin when Kípi counts the windows, find the 8 discoveries, and cross the dark village under the stars.
- [x] **2.20 [frontend] A friendlier village, with distance and life:** one open floor with space between things, far dunes on the horizon with the ruin out of reach, the old house under a dune, cloths against the wind, the yard where pots dry, and the little creatures of the dust (RF96, RN106, RN131, RN136; pending: P-36, P-37). *Depends on 2.19.* *Verify:* walk home without anything in the way, see the creatures hide and come back, find the 8 discoveries, and cross the dark village to where the game started.
- [x] **2.21 [frontend] How the game answers the player**, in three steps that the product owner plays one by one: walking; talking and examining; the things of the world and the menu (RF07, RN132, RN139). *Depends on 2.20.* *Verify:* the product owner plays after each step and approves how it feels and sounds.
- [x] **2.22 [frontend] An objective that is clear:** its name appears large and then goes to the corner, and a star at the edge of the screen shows the way when it is new or when the player is lost (RF140, RF146, RN150, RN153, RN154). *Depends on 2.12, 2.21.* *Verify:* start the game and know at once what to do and to which side to go, then stay far from the goal and see the star come back.
- [x] **2.23 [frontend] Map of the village**, as a tab of the menu and with the key M: Rember draws each area as he walks, and the star shows the goal, after its sheet is approved (RF144, RF146, RN106, RN122, RN148). *Depends on 2.22.* *Verify:* walk through the village, open the map and see only the places visited, where Rember is and where the goal is.
- [x] **2.24 [frontend] A house that is easy to find**, after a tester read "Ir para casa" and did not know where to go: Kípi says where the house is, the house has its own mark, the star at the edge gets weaker but stays, and the map starts with the house drawn. The sheet and the lines are approved first (RF144, RF146, RN106, RN154, RN155). *Depends on 2.23.* *Verify:* someone new walks home without asking which house it is.
- [ ] **2.25 [frontend] Going in and out of the house**, after the same test: after the radio the player is free, with the power on, and the blackout waits for a new objective. After the goodbye the door still opens. The lines are approved first (RF55, RN112, RN128). *Depends on 2.24.* *Verify:* after the radio, look around the house, go out and come back, then start the blackout. After the goodbye, go in, talk to Kípi and leave again.

**Ready when:** someone who has never seen the game plays scene 1 without help.

## Phase 3: The capsule

Goal: Rember travels to Margem Fria and finds the journal.

- [ ] **3.1 [frontend] Ship cabin and star map**, showing only the known places, also as a tab of the menu, after the sheet of the ship is approved (RF03, RF05, RF06, RF96, RF144, RN01, RN106, RN131, RN148; pending: P-34). *Depends on 2.4, 2.12.* *Verify:* open the map and see only Poeira Baixa and Margem Fria.
- [ ] **3.2 [frontend] Travel between places** (RF04). *Depends on 3.1.* *Verify:* choose Margem Fria, fly and land.
- [ ] **3.3 [frontend] Scene 2, the journey**, with its art and approved lines (RF55). *Depends on 3.2.* *Verify:* play from takeoff to landing.
- [ ] **3.4 [frontend] Scene 3, the camp**, with its map, characters and approved lines, after the sheet of Margem Fria is approved (RF55, RF96, RN53, RN54, RN106, RN131; pending: P-08, P-34). *Depends on 3.3.* *Verify:* talk to the whole team, to the head of the excavation and to Próxi, and enter the old ship.
- [ ] **3.5 [frontend] Notebook with the *Diário* tab** and the 16 excerpts (RF20 to RF22, RF30, RF31, RN20, RN21, RN24, RN26; pending: P-05). *Depends on 2.4.* *Verify:* open the notebook and see the 16 closed excerpts, some with stains.
- [ ] **3.6 [frontend] Scene 4, the capsule**, with its map and approved lines (RF55, RF96, RN131). *Depends on 3.4, 3.5.* *Verify:* examine the old ship, find the capsule and open the notebook for the first time.

**Ready when:** scenes 1 to 4 can be played in a row, and the save works in all of them.

## Phase 4: The first translation

Goal: the player opens the first excerpt with their own hands, and the prologue is complete.

- [ ] **4.1 [frontend] Scene 5, the translator:** the call with Única on the ship's screen (RF06, RF55). *Depends on 3.6.* *Verify:* play the call and see Querna appear on the map.
- [ ] **4.2 [frontend] Map and art of the documentation center**, with the clerk and Míro, after its sheet is approved (RF96, RN91, RN94, RN106, RN131; pending: P-19). *Depends on 2.1.* *Verify:* walk through the center, and the product owner approves the images.
- [ ] **4.3 [frontend] *Palavras* tab** of the notebook (RF32, RN36; pending: P-10). *Depends on 3.5.* *Verify:* a learned word appears with its meaning and origin.
- [ ] **4.4 [frontend] Translation moment** (RF34, RF35, RN30 to RN35). *Depends on 4.3.* *Verify:* choose a wrong option and hear Rember's comment, then choose the right one and see the excerpt open.
- [ ] **4.5 [frontend] Scene 6, the documentation center**, up to the title COSMOS (RF10, RF55, RN02, RN04, RN05, RN25, RN53, RN57; pending: P-08). *Depends on 4.1, 4.2, 4.4.* *Verify:* play until the three destinations appear on the map, followed by the title.

**Ready when:** the prologue can be played from start to end without errors, in 20 to 25 minutes.

## Phase 5: The MVP online

Goal: other people play the prologue, and we learn from them.

- [ ] **5.1 [frontend] Main menu and settings:** continue, new game and volume (RF61). *Depends on 2.8.* *Verify:* start, leave and continue from the menu.
- [ ] **5.2 [frontend] Final music and sounds** of the prologue, with the music of the other places (RF94, RN97; pending: P-23). *Depends on 2.17.* *Verify:* each place has its song, and the main theme returns at the approved moments.
- [ ] **5.3 [frontend] The prologue played from start to end**, with the fixes it needs and a closing screen after the title (RNF08). *Depends on 4.5, 5.1, 5.2.* *Verify:* the product owner plays everything and approves it.
- [ ] **5.4 [frontend] Closed test version published** (pending: P-22, P-25). *Depends on 5.3.* *Verify:* open the game on another computer, through the link.
- [ ] **5.5 [docs] Test with players**, with what we learned recorded and turned into decisions, fixes or backlog items (pending: P-25). *Depends on 5.4.* *Verify:* a summary of the test approved by the product owner.

**Ready when:** the invited players finished the prologue and we know what to change.

## After the MVP

The results of 5.5 decide how the rest is planned. The direction is in [`../project.md`](../project.md#after-the-mvp), and loose ideas are in [`backlog.md`](backlog.md).
