# Specification: Objectives

**Product:** Cosmos
**Section:** Mechanics › Objectives, discoveries and the game menu
**Spec version:** 1.4
**Date:** 2026-12-30
**Status:** Confirmed

---

## Context and goal

The player always knows what to do now, sees it being completed and finds the next thing to do right away. The star and the goal light ([`scenes.md`](scenes.md), RF58) show **where**, and a star at the edge of the screen shows the way when the place is far (RF146). The objective says **what**, and the menu keeps what was already done.

Curiosity is still what moves the game: an objective gives a direction and never explains the mystery. The name the player sees is *Objetivos* (product decision, 2026-12-29).

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF140 | **Current objective:** a text says what to do now, first large and then small in the corner of the screen, without a box (RN150, RN153). | 2 |
| RF141 | **Objective completed:** the star of the sign lights up, together with the reward of RF58, and the next objective appears. | 2 |
| RF142 | **Game menu:** opened with Esc, it stops the game and shows the current objective and the completed ones. The arrows to the sides change the tab. | 2 |
| RF143 | **Discoveries:** a tab of the menu counts the optional things the player looked at in each place, such as 5 of 7. | 2 |
| RF144 | **Map of the place:** a tab of the menu, also opened and closed with the key M, shows the sheet where Rember draws the place while he walks, where he is and the goal. With the ship (3.1), it also shows the places he knows. | 2 (place), 3 (places) |
| RF145 | **Keeping a discovery:** when the player sees something new, its glint turns into sparks that fly to who is with Rember or, when he is alone, to him. Each one has a higher note than the one before. With the last glint of a place, a light spreads over the floor and the companion is happy for a moment. | 2 |
| RF146 | **The way to the goal:** when the goal is outside the screen, a star with an arrow at the edge shows the direction (RN154). | 2 |

## Rules

| # | Rule |
| --- | --- |
| RN140 | There is only one current objective at a time. |
| RN141 | An objective is short, starts with a verb and says what to do. It never says what will happen, and never where to find what the player has to search for (RN122). |
| RN142 | The sign hides during conversations and while the scene does not wait for the player. |
| RN143 | The next objective appears as soon as the scene waits for the player again. If a conversation comes between the two, it appears after the conversation. |
| RN144 | An objective is part of the scene, and its text is in the content files (RN50). Every time a scene waits for the player to do something, it has an objective, and the content checker guards this. |
| RN145 | Discoveries never block the story (RN54) and are never the current objective. The total appears only for a place Rember already visited, so that no unknown place is revealed (RN01). |
| RN146 | There are no points, coins or levels. What the player gains is part of the story: a place, a word, an excerpt, a conversation. |
| RN147 | The menu opens only while the player controls Rember. |
| RN148 | The map in the menu only shows. To travel, the player goes to the ship (RF04). |
| RN149 | The progress keeps completed objectives and discoveries by ID (RN64), so that they are there when the player continues. |
| RN150 | In the corner, the sign of the objective never competes with the scene: a small star and small letters with a dark outline, with no frame. It is clear when the objective is new, and gets a little weaker after 6 seconds, but can always be read. It never disappears while there is something to do (product decision, 2026-12-30). |
| RN151 | Some discoveries are **secrets**. A secret has no glint and does not count in the total. The star shows only when Rember can already interact with it. Its sparks have the rust color and it has its own sound. The menu shows *Segredos* only after the first one is found, and never says how many there are or whether there are more (product decision, 2026-12-29). |
| RN152 | The world gives the sign of a secret: something is dark, silent or out of place. Kípi looks at it when she is near, but this is only an extra help, because she stays in Poeira Baixa (RN128 of [`scenes.md`](scenes.md)) (product decision, 2026-12-29). |
| RN153 | A new objective appears large, at the top and in the middle, for 2.5 seconds, with two short notes. Then its star flies to the corner, where the small sign stays. The player can walk all the time. A conversation in the middle only pauses it (product decision, 2026-12-30). |
| RN154 | The star at the edge is strong for 6 seconds when the objective is new or when Rember enters another room. After that it gets small and weak, but stays, because a tester did not know where to go after it went away. It gets strong again, and the sign gets clear, after 20 seconds without getting closer to the goal, and weak again when he is on the way. Talking to someone or looking at something starts this time again. It never shows a line to follow, never shows while the goal is on the screen, and never shows the way to what has to be searched for (RN122) (product decision, 2026-12-30). |
| RN155 | The map starts with only the house of Rember, because he knows it by heart. Each other part appears when he walks through it, and is saved. Why the rest starts empty is never explained in the game: the wind changes the ground, so he draws it again. An empty part is only paper, with no sign of what is there (product decision, 2026-12-30). |
| RN156 | On the map there are only three names: *minha casa*, *praça* and *secagem*. The dark house, the old house and the ruin have none. The far dunes and the ruin are drawn only after Kípi counts the windows (product decision, 2026-12-30). |
| RN157 | Each discovery already made has a rust star on the map. The map never says what is missing, and never shows a secret, not even one already found (product decision, 2026-12-30). |
| RN158 | The goal has the ivory star on the map, also over an empty part, without a line to follow. What has to be searched for has none (RN122). When the map closes, the star at the edge of the screen is strong again for 4 seconds (product decision, 2026-12-30). |
| RN159 | There is no small map on the screen while the player walks, so that the eyes stay on the world (product decision, 2026-12-30). |

## Screens

| Screen | Requirements |
| --- | --- |
| Sign of the current objective | RF140, RF141 |
| Star at the edge of the screen | RF146 |
| Menu, tab *Objetivos* | RF142 |
| Menu, tab *Descobertas*, simple for now (product decision, 2026-12-29) | RF143 |
| Menu, tab *Mapa* | RF144 |

## Pending

None.
