# Specification: Visual guide

**Product:** Cosmos
**Section:** Presentation › Shapes, materials, objects and people
**Spec version:** 1.14
**Date:** 2026-12-30
**Status:** Confirmed

---

## Context and goal

How to decide the shape of a house, a machine, an object or a person **before drawing it**, so that nothing is drawn at random. The story takes place far from Earth, thousands of years from now: a room that looks like one of ours is a mistake.

Colors, accents, resolution, sound and the rules of what moves are in [`art-and-sound.md`](art-and-sound.md). The culture behind each place is in Notion ([Guia Visual](https://app.notion.com/p/4442052a266d8192a2ebc016cd6b5e9d)). This file is the source of truth for shapes, materials, sizes and what is forbidden.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF100 | **Place sheet:** each place has a sheet that answers the questions of *How to write a place sheet*. | 2 to 4 |
| RF101 | **Item sheet:** each important object has a line in the item table of its place. Common objects, such as pots and stools, follow the place sheet. | 2 to 4 |
| RF102 | **Character sheet:** each character who appears in the game has a sheet with the questions of *People*. | 2 to 4 |

## Rules

| # | Rule |
| --- | --- |
| RN100 | Every shape answers a need of the place: climate, energy, work or power. If nobody can say why it has that shape, it is redrawn. |
| RN101 | No object copies the shape of an Earth object, but its use is clear at first sight. Exceptions: relics, remains of the Exodus, the places of the Solar System, and old analog technology (tube screens, dials, radio), which belongs to the art direction. |
| RN102 | The origin of an object is clear at first sight. Each one follows a line of the table *Origins*. |
| RN103 | Every machine of the Second Flame (*Segunda Chama*) has the same signs, in any place: a symmetrical shape with straight cuts, metal bands, and thin slits of white light in groups of three. The size and the shape change with the place. |
| RN104 | Sizes follow the table *Sizes*, always compared to a person (product decision, 2026-12-28). |
| RN105 | People decorate what they use every day, by hand, with the pattern of their place. A pattern belongs to a single place and never appears on a machine of the Second Flame. |
| RN106 | No drawing starts before the product owner approves the sheet of the place and, for an important object, its line in the item table. |
| RN107 | Every drawing passes the *Checklist* before it is shown to the product owner. |
| RN108 | The buildings of a place share the same typical shape. They differ in size, wear and use. |
| RN109 | No character is drawn before the product owner approves the sheet of that character. The sprite, the poses and the portrait follow the same sheet (product decision, 2026-12-28). |

### Origins

| Origin | Shape | State |
| --- | --- | --- |
| Earth and the Exodus | Familiar to the player, strange to Rember | Broken, faded, incomplete |
| Second Flame | Precise and symmetrical (RN103) | Old but firm. Working machines give light. Nobody understands them |
| Common people, today | Made by hand, with local material | Worn, mended, a little irregular |
| The Empire, today | Large, repeated, cold | Clean and whole ([`art-and-sound.md`](art-and-sound.md), RN94) |

### Sizes

One tile is 16 pixels.

| What | Size |
| --- | --- |
| Adult, standing | 40 pixels high (2.5 tiles) and about 14 wide |
| Free path between objects | At least 2 tiles wide |
| Passage or door | At least 3 tiles wide |
| Back wall of a common house | 4 tiles high |
| Table or bench | Its top reaches the waist of a person |
| Seat | Its top reaches the knee of a person |

## How to write a place sheet

Answer in this order. Each answer comes from the one before it.

1. **Needs:** what do the climate, the energy and the work impose?
2. **Materials:** what is there to build with?
3. **Shape:** which shape solves the needs with these materials?
4. **Color:** which main color does the place have, and what has another one?
5. **Light:** where does it come from, with and without power?
6. **Pattern:** how do people decorate their things?
7. **Life:** what moves here, and what makes it move? Fill in the table of *Life of a place*.
8. **Never:** what must not appear here?

A new fact about the world, such as a climate or a machine, goes to Notion before the sheet is approved.

## Life of a place

No room is completely still ([`art-and-sound.md`](art-and-sound.md), RF96, RN130 to RN134). Rember's house is the model. The sheet of each place answers these questions:

| Part | Question | In Rember's house |
| --- | --- | --- |
| Air | What floats, falls or blows, inside and outside? | Dust in the light. Outside, dust that runs with the wind and goes around the house |
| Light | How does the light breathe? What does it do to the shadows? | The column beats like a heart. The flame moves, and the shadows move with it |
| Machines | What shows that they are working? | A light runs to the kitchen, and the needle of the radio trembles |
| People | What do they do while nobody talks to them? | Kípi floats, blinks and follows Rember with her eyes. When something new is near, she looks at it |
| Sound | What is always heard, and what is missed when it stops? | The hum of the column and the wind |
| Change | What stops, and in which order, when the room changes? | In a blackout, the slits die one by one from the top, the hum stops, and only the wind and Kípi's light are left |

1. Each answer comes from the needs, the materials and the light of the place, so two places never have the same life.
2. When a part does not exist in a place, the sheet says why. A dead place can be almost still, but only as a choice, and what is left there matters more.

How to build it is in `cosmos-frontend`, in `docs/maps.md`, section *Life*.

## Checklist

- [ ] The sheet was approved (RN106, RN109)
- [ ] I can say, in one sentence, why each thing has this shape (RN100)
- [ ] Without the relics, nothing would look like a house or an object of today (RN101)
- [ ] The origin of each object is clear (RN102, RN103)
- [ ] A person next to each object has the right size (RN104)
- [ ] The pattern of the place appears, and no other (RN105)
- [ ] Colors follow [`art-and-sound.md`](art-and-sound.md) (RN90 to RN96)
- [ ] Everything in the *Life* table of the sheet moves, and stops with its cause (RN130, RN131)
- [ ] Watching the room for half a minute without touching anything, it looks alive, and nothing distracts from the goal (RF96, RN132)
- [ ] Nothing that should move is painted still (RN134)
- [ ] The eyes find Rember at once. Each loose object has a reason to be there, and none only fills a space
- [ ] What Rember can touch or pass close to answers him, following the checklist of [`game-feel.md`](game-feel.md) (RN139)
- [ ] Nothing from the *Never* line is there

## Sheets

| Place | Sheet | Needed by item |
| --- | --- | --- |
| Poeira Baixa | Below | 2.6 |
| Rember's ship | To be written | 3.1 |
| Margem Fria | To be written | 3.4 |
| Documentation center | To be written, after P-19 | 4.2 |
| Places outside the prologue | After the MVP | |

### Poeira Baixa

| Question | Answer |
| --- | --- |
| Needs | Dust carried by a wind that always blows from the same side. Hot days, cold nights and frequent blackouts |
| Materials | Hardened dust, stone, clay and cloth. Metal is rare and reused |
| Color | The dust of the ground is cyan that leans to blue, and the houses, made of it, are grayer. Clay, cloths, windows and people are warm (RN90) |
| Shape | A prow: a thick, closed point against the wind, straight walls and corners cut on the diagonal. Few windows, deep, away from the wind. Walls so thick that niches are carved in them |
| Light | A power column in the center of each house. In a blackout, only candles |
| Pattern | Wavy lines, like the marks of the wind on dust, on blankets, mats and pots |
| Life | The column *In Rember's house* of [*Life of a place*](#life-of-a-place) |
| Never | Crystal, gold, luxury, plants, wood, square rooms, furniture on four thin legs |

1. On every map, the wind comes from the **left**. All the houses point to that side.
2. The tip of each column goes through the roof and shines outside. In a blackout, every tip of the village goes out together.
3. The entrance is on a protected side, with a small hall and a grate on the floor to hold the dust.
4. Outside, dust gathers against the point of the house.

| Item | What it is for | Origin and material | Size, in tiles | What makes it different |
| --- | --- | --- | --- | --- |
| Power column | Gives light and heat, and feeds the kitchen through a line in the floor | Second Flame, metal | Base 5 wide, shaft 2 wide, up to the roof | Nobody knows how it works (RN103) |
| Stone door | Closes the hall against the dust | Common people, stone | 2.5 across | A wheel that rolls to the side |
| Window | To see the village | Common people, hardened dust | 5 × 3 | Deep, with eight sides and no curtain |
| Niches | To keep things | Carved in the wall | 1.5 × 2 each | They replace shelves and cupboards |
| Sleeping hollow | To sleep | Hardened dust, blankets | 4 × 5.5 | A hollow in a raised block, with no bed frame |
| Bench | Rember's work | Hardened dust | 1.5 deep | Grows out of the wall and has no legs |
| Chest | To keep clothes away from the dust | Common people, hardened dust and stone | 3 × 2 | A trough with a point against the wind, closed by a heavy slab with rope handles |
| Shell seat | To rest near the column | Hardened dust, blanket | 3 × 4 | A shell that holds the heat |
| Warm plate | To cook | Second Flame plate on a bench of hardened dust | 2.5 wide | No fire: the column heats it |
| Candle | Light during a blackout | Common people, wax | Less than 1 | The warmest light of the house. In a blackout, the only thing that gives color back (RN90, RN136) |
| Radio | Official news | The Empire, reused and mended | 1.5 × 1.5 | Analog, with rounded corners |
| Library | To keep what Rember studies | Hardened dust, with niches | 3.5 × 3 | A low block that grows out of the wall, with books, rolls of cloth and clay plates |
| Work table | To clean what he finds | Hardened dust, a cloth and tools | 3.5 × 2.5 | On it, a piece of metal of the Second Flame, half clean and half inside the dust |
| Mended pot | Rember's hobby: to rebuild broken pots | Common people, clay | 1.5 × 1.5 | The last piece is from another pot, and does not fit |
| Labels | To say what each thing is and where it came from | Rember, by hand | Less than 1 | Only what he studied has one |
| Chess knight | A relic ([`items.md`](items.md)) | Earth | Less than 1 | The only thing in the house that looks like Earth, and the only one with a **blank label** |

The **office** is around the window and the bench: the library, the work table, the niches and the bench. It shows who Rember is without anyone saying it: an archaeologist who knows what everything there is, except the knight (product decision, 2026-12-30).

#### The village outside

Product decision, 2026-12-29. The ground, the houses and the sky changed on 2026-12-30, because equal houses in rows looked too basic. They changed again on the same day, because everything was too close together and the empty blue ground around it had no life.

| Question | Answer |
| --- | --- |
| Needs | The dust is rising, and everyone has little time to put their things away and go home. Whoever is outside needs to find the way. Energy is short, so neighbors cook together |
| Shape | One open and large floor, with **distance between things**. Prow houses of the same family, each one different: small, tall, long, or one on top of another, all pointing to the wind. They stand in small groups at different heights, never in a row. The square is a circle of flat stones in the open. A low wall with a few steps, a patched cloth on a mast and a lamp by the door mark the house of Rember, so that a new player knows it at once (product decision, 2026-12-30). Beyond the edge of the ground there are far dunes and the sky |
| Light | The square is the lightest place. The rest comes from the houses: the tips of the columns, with three slits, and the windows, in a warm light that falls on the blue dust. Kípi lights the floor around her |
| Life | See the table below |
| Never | Green, gold objects, plants, street lamps, signs, square houses, people standing with nothing to do |

| Part | In the village |
| --- | --- |
| Air | Dust that runs to the right, small whirls of dust now and then, and gusts that cross the street and shake the cloths. A cloth also shakes when someone passes close to it. The wind gets stronger on the way home. It covers the footprints |
| Light | The tips of the columns beat slowly |
| Machines | The columns, and the hot plate of the square, with steam from the pot |
| People | Everyone is busy, and goes home little by little. Whoever stands without working turns to Rember when he passes. The wheel of the door rolls to let them in. Now and then, a shadow passes behind a window |
| What answers | A pot knocks and shakes on its base when Rember touches it, the guide rope moves when he comes close, and the clay flutes give a note when he passes ([`game-feel.md`](game-feel.md)) |
| Creatures | The little ones of the dust look at whoever passes, and hide when someone is close |
| Sound | The wind, the cloths that flap and the clay flutes |
| Change | The street starts full and is almost empty when Rember gets home, so that the blackout weighs more. In a blackout, every tip and every window goes out together. The wind and the cloths continue |

1. In the prologue, the village has **24 windows, and 21 have light**. The 3 dark ones belong to a single house, whose column is also out, because Kípi counts them. The house of Rember has no window on the side the player sees, so it is not counted, and its lamp is not a window. Why that house went dark is not explained (P-33).
2. Nobody is near the dark house, and dust covers part of its door. The silence there calls attention. It is the first secret of the game ([`objectives.md`](objectives.md), RN151).
3. Whoever has something to say stays on the street until the player talks to them, so that no discovery is lost. The others go home as Rember passes.
4. The guide rope goes from outside the village to the house of Rember, so it also shows the way to the player.
5. The game starts **before the village**, in the open dust. Rember and Kípi walk for some seconds, and the player finds the little creatures, the old house, the rope, the lights and the people little by little. The whole way home takes about 30 seconds without stopping.
6. **Few things, and large floors**, so that the eyes find Rember at once: 11 pots, 8 of them in the yard where they dry, 3 benches, 1 set of flutes, 1 windbreak, 1 clothes line and 4 lines of cloth against the wind. The cloths of the rope have a single color. The floor between things is large, but never the same for a whole screen: a dune, a stone, a line of cloth or a creature is always in view (product decision, 2026-12-30).
7. In the blackout, Rember crosses the village alone with the candle, back to where the game started. Nobody is on the street, no window has light, and there is color only around the flame. Nobody speaks (product decision, 2026-12-30).
8. **The way home goes between the houses and the square**, along the guide rope, so that the player passes close to almost everything there is to see. It bends, and so the next thing appears little by little. The dark house stands apart, a few steps away from the way, and only its silence calls (product decision, 2026-12-30).
9. **Nothing looks placed on the ground.** The wind piles dust on the point of each house, the walls are dirty near the floor, the roofs have dust on the side of the wind, and the shadow touches the base. What is ancient goes into the ground (product decision, 2026-12-30).
10. **The horizon:** beyond the edge there are three lines of far dunes and then the sky, so that the world is larger than the village. On the way home, the dust in the air hides almost all the stars. In the blackout, all of them show, and the sky keeps its color while the ground loses its own, because the stars do not depend on the power (RN136). The player sees it at the start of the way, when Kípi counts the windows and at the end of the dark crossing (product decision, 2026-12-30).
11. **The ruin:** a giant broken ring of the Second Flame, small on the horizon, between two lines of dunes. It is **far away and out of reach**, because a ruin right in the village looked like too much of a coincidence. The player sees it when Kípi counts the windows. Nobody speaks about it and it has no glint. What it was is not decided (P-36).
12. **The old house:** near the start of the way, a dune covers a house and only its roof and the dead tip of its column are out. Nobody speaks about it. It shows without words that the dust already took houses from the village, and it is not one of the 24 windows (product decision, 2026-12-30).
13. **The little creatures of the dust:** round, as big as a pot, in the color of the dust, with large eyes, a small smile and a crest that bends with the wind. They live in the ground and put only half of the body out. They look at Rember, hide in a puff of dust when he is close and come back when he leaves. They have no glint and are not a discovery: they are there so that the place is alive and friendly. In the blackout only two of them stay, close to the end of the way, looking at the candle (product decision, 2026-12-30). Nobody speaks about them, and their name is not decided (P-37).

| Item | What it is for | Origin and material | Size, in tiles | What makes it different |
| --- | --- | --- | --- | --- |
| Guide rope | To find the way home by hand when the dust rises | Common people, rope and strips of cloth on posts of hardened dust | Posts less than 2 high | The cloths have the wavy pattern, and flap to the right |
| Hot plate | Neighbors cook on a single plate, to spend less energy | Second Flame plate on hardened dust | 6.5 × 4 | Three slits of light, and benches around it. It is the heart of the village |
| Clay flutes | Sound with the wind, and warn that the dust is coming | Common people, clay | 3 × 3 | Open mouths cut on the diagonal, turned to the wind |
| Windbreak | Keeps the dust away from the pots | Common people, hardened dust | 3 × 4 | A curved wall, open to the right |
| Clothes line | To dry the cloths of the house | Common people, rope and cloth | 6 × 3 | The cloths have lines and lean to the right |
| Cloths against the wind | To hold the dunes, so that they do not cover the houses | Common people, posts and old cloths | 7 or 8.5 × 2 | Tied to a post on each side, in rust, ochre, cream and plum, and always full of wind |
| Drying yard | The pots dry here before they go to the fire | Common people, two slabs of hardened dust | 9.5 × 2 each | The slabs have a point turned to the wind, like the houses |
| Old house | It was a home. The dune covered it | The same as the other houses | 9 × 6 out of the ground | No light, and its door is almost all under the dust |
| Window, from outside | To give light to the home | Common people, hardened dust | 2 × 1 | Eight sides, in a row, away from the point |
| Ruin | Unknown (P-36) | Second Flame, metal, worn | 7.5 × 5 on the screen, because it is far | The only round shape of the horizon, and the only one that nobody uses |
| Patched cloth of the house of Rember | To find his house from far away | Common people, a large old cloth on a mast of hardened dust | Cloth 4 × 2, mast 6 high | Rust, with the wavy pattern and a **light patch** sewn by hand, like the patch of Rember and Kípi. No other house has one. It is next to the steps and not on the roof, because the roof is outside the screen for whoever comes along the way |
| Clay lamp | Light on the door of Rember | Common people, clay, fed by the column | 1 × 1 | Eight sides, with wavy cuts that let a warm light out. The only one of the village. It goes out with the power |
| Tip of the column | The end of the power column | Second Flame, metal | 1.5 × 2 | Three slits (RN103) |

#### The map of the village

Sheet of the map that Rember draws ([`objectives.md`](objectives.md), RF144, RN155 to RN159). The map of any other place follows it.

| Part | How it is |
| --- | --- |
| What it is | A loose sheet of paper, folded twice, with worn edges. Not the notebook, which opens only later |
| Who made it | Rember, by hand, while he walks |
| Lines | Dark brown ink, 1 pixel, a little irregular. Far things and the path are lighter and broken |
| Houses | The same shape as in the village: the point to the wind, the tip of the column, a round door. Lit windows are warm, and those of the dark house are dark |
| Living things | The little creatures, each with two eyes. No person is drawn, because people move |
| Edge of what is drawn | The lines end in dots, as if the hand had stopped |
| Rember | A small figure with his colors and a rust ring on the ground. Inside his house, he is at its door |
| Discoveries | A rust star of 7 pixels |
| Goal | The ivory star with a dark outline, larger than the others. It opens and closes slowly |
| Letters | The small font, in ink. Only the names of RN156 |

*Never:* the north or a compass, numbers, a scale, a legend, a mark on what was not found.

#### Drawings

Reference: [`mockup-seiva-house-power.png`](../assets/mockup-seiva-house-power.png) and [`mockup-seiva-house-blackout.png`](../assets/mockup-seiva-house-blackout.png). They were drawn before this guide and before the colors, and the game differs from them: the blankets, mats and pots have the wavy pattern, the chest has its own shape, and Rember's bench is along the inner wall, so that nothing blocks the niches.

## People

1. Each character is recognized by the silhouette alone, without the face.
2. People are a little lighter than the background, so that they are found at once ([`art-and-sound.md`](art-and-sound.md), RN96).
3. Whoever walks is drawn in four directions: down, up, left and right. On a diagonal, the character uses the closest one.
4. What a character carries stays on the same side of the body in every direction.
5. The face shows who has power: distant in those who have it, lively in common people ([`art-and-sound.md`](art-and-sound.md), RN135).

| | Rember | Kípi |
| --- | --- | --- |
| What it is | A person | A small being of light between two shells that do not touch. Rember found her broken and mended her |
| Origin | Common people | Second Flame: symmetric, with three lights, which are two eyes and a small mouth |
| Silhouette | Tall and thin, shoulders a little bent from reading | Round, always floating, up to Rember's waist |
| Hair | Short and straight, combed to one side, with one lock out of place. Light blond | None |
| Clothes | A long worn coat, brown, with a high collar against the dust | None: smooth light shells |
| Own mark | A side bag, with the notebook inside, and a rust patch on the collar, the same as Kípi's | The rust patch on the lower shell, made by Rember |
| Face | Kind: round, raised eyebrows, large eyes with a point of light, a small smile, no dark circles under the eyes. Normal, happy, surprised, worried | Normal, happy, curious, shy, closed |
| Poses in the prologue | Standing, walking, carrying the candle | Floating to each side, scared, falling, closed, opening, peeking, happy, curious, shy, printing and holding the strip of paper |
| Always moving | The walk | Floats, blinks and follows Rember with her eyes. Close to something he has not seen yet, she looks at it, and so awakens curiosity without a sign on the screen |
| Never | Crystal, gold | Arms, legs, gold |

### The people of Poeira Baixa

They have the same scale and outline as Rember, long coats in plum, rust, ochre, blue or cream, with the wavy pattern on the hem, scarves or hoods against the dust, and lively faces. The dialogue box shows what they do, not their names. They know Kípi and talk to her as to a neighbor, but nobody outside the house of Rember knows that her light does not go out (product decision, 2026-12-29).

| Who | Own mark | What they do |
| --- | --- | --- |
| Cook (*Cozinheira*) | Hair in a bun, light apron | Stirs the big pot of the square |
| The two with the pot (*Carregadora*, *Carregador*) | Always together, with a pot as big as them | Carry it home |
| Woman of the cloths (*Moradora*) | Long dark hair, light shawl | Takes the cloths before the wind does |
| Child (*Menina*) | A tuft of hair, eyes closed | Runs with a hand on the guide rope |
| Old man (*Senhor*) | White beard, patched coat | Sweeps the dust from the door, and it comes back |
| Man on the roof (*Morador*) | Hood, patched coat | Cleans the tip of the column |
| Six neighbors who do not speak | Hoods, shawls, a bundle on the back | Eat in the square, and go home |

Approved drawings of Rember: [`../assets/rember/`](../assets/rember/). The player must like him at first sight, so the first portrait of him in the game is the normal one, with the small smile. He must also react to what he hears: a sad or tense line never uses the smiling face. The patch shows, without words, that he and Kípi take care of each other (product decision, 2026-12-29).

Approved drawings of Kípi: [`../assets/kipi/`](../assets/kipi/). She closes because she is afraid of the dark, not because she runs out of power. Her light is ivory and never goes out. She prints messages and copies on strips of paper (product decision, 2026-12-29).

## Pending

- **P-36**: what the ruin of Poeira Baixa was.
- **P-37**: what the little creatures of the dust are called.
