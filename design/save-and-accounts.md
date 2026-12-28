# Specification: Save and accounts

**Product:** Cosmos
**Section:** Player › Saved progress and login
**Spec version:** 1.0
**Date:** 2026-12-28
**Status:** Draft, with pending decisions (see *Pending*)

---

## Context and goal

The player can close the game and continue later. Without an account, progress stays in the browser. With an account, it stays in the database and can be opened on another computer.

The MVP has only the browser save. Accounts come with the backend, after the MVP.

## Requirements

| # | Requirement | Phase |
| --- | --- | --- |
| RF60 | The game saves the player's progress in the browser. | 2 |
| RF61 | The player can continue from the saved progress or start a new game. | 2 |
| RF62 | Create an account and log in with email and password. | Later |
| RF63 | Log in with Google. | Later |
| RF64 | With login, progress is saved in the database, through the API. | Later |

## Rules

| # | Rule |
| --- | --- |
| RN60 | Browser and API are two adapters of the same port, *save progress*. The rules of the game do not know which one is in use. |
| RN61 | Without login, progress is saved in the browser. With login, through the API. |
| RN62 | The game can be played without an account. |
| RN63 | The game saves by itself when the player enters a room and when a scene ends. Each player has one saved game (pending: P-11). |
| RN64 | Progress is stored by content IDs (scenes seen, excerpts opened, symbols, items, choices), never by the texts. |
| RN65 | The backend checks only the format of the progress it receives. It does not run the rules of the game again. |
| RN66 | Starting a new game over an existing save asks for confirmation (pending: P-11). |

1. What happens to the browser progress when the player logs in is pending (P-12).
2. Password recovery (P-13) and account deletion (P-14) must be decided before accounts are built.

## Screens

| Screen | Requirements |
| --- | --- |
| Main menu: continue, new game | RF61 |
| Create account and log in | RF62, RF63 |

## Pending

- **P-11**: when the game saves and how many saves each player has.
- **P-12**: browser progress when the player logs in.
- **P-13**: password recovery.
- **P-14**: account deletion.
