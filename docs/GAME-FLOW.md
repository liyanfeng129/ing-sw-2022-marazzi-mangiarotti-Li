# Game flow

The rules of Eriantys **as this codebase implements them** — setup constants, the
round structure, the turn state machine, influence and conquest, the end conditions,
and all twelve character cards.

Every number here was read out of the code; where the implementation diverges from
the published rulebook, that is noted.

- [Setup](#setup)
- [A round](#a-round)
- [The turn state machine](#the-turn-state-machine)
- [Planning phase](#planning-phase)
- [Action phase](#action-phase)
- [Influence and conquest](#influence-and-conquest)
- [Coins and expert mode](#coins-and-expert-mode)
- [Character cards](#character-cards)
- [End of the game](#end-of-the-game)

---

## Setup

`Game.startGame()`, `Table.tableInit()`, `Table.initIslands()`, `Player` constructor.

| Element                 | 2 players                      | 3 players                      |
| ----------------------- | ------------------------------ | ------------------------------ |
| Islands                 | 12                             | 12                             |
| Clouds                  | 2, holding **3** students each | 3, holding **4** students each |
| Entrance (`waitingRoom`) | **7** students                 | **9** students                 |
| Towers                  | **8**                          | **6**                          |
| Assistant cards in hand | 10                             | 10                             |
| Bag at start            | 120 students                   | 120 students                   |
| Character cards drawn   | 3 (expert mode only)           | 3 (expert mode only)           |

Student colours are an `int[5]` indexed by
`SType{RED, YELLOW, PINK, BLUE, GREEN}` — see
[Architecture → representation choices](ARCHITECTURE.md#representation-choices-worth-knowing).

```mermaid
flowchart TD
    START(["startGame()"]) --> CHK{"players.size() == n_Player ?"}
    CHK -->|no| ERR["GameStartingError"]
    CHK -->|yes| ISL["12 islands created<br/>Mother Nature on island 0"]
    ISL --> SEED["bagSet1() draws 2 of each colour<br/>→ one student onto islands 1-11,<br/>skipping island 6"]
    SEED --> CLOUDS["create clouds<br/>2P: 2 × 3 · 3P: 3 × 4"]
    CLOUDS --> EXP{"expert mode ?"}
    EXP -->|yes| CARDS["initCharacter(): 3 of 12 cards<br/>drawn at random"]
    EXP -->|no| SKIP["no character cards"]
    CARDS --> WALLET["each player gets a Wallet<br/>(1 coin)"]
    SKIP --> ENT
    WALLET --> ENT["fill each entrance<br/>2P: draw(7) · 3P: draw(9)"]
    ENT --> ST["gameState = PlanningState(0)<br/>gameStarted = true<br/>gameStartingTime recorded"]
    ST --> DONE(["ready"])
```

Two details specific to this implementation:

- **Mother Nature starts on island 0**, set in the `Table` constructor, and islands
  **0 and 6** receive no initial student — island 6 is explicitly skipped by
  `initIslands()`, which is the rulebook's "island opposite Mother Nature".
- The bag starts at **120** students (`Config.NSTUDENTSINBAG`), not the rulebook's
  130; the ten students placed on islands during setup come out of that 120.

---

## A round

```mermaid
flowchart LR
    subgraph R["One round"]
        direction TB
        P["<b>Planning</b><br/>refill clouds<br/>every player plays one Assistant"]
        A["<b>Action</b> — repeated per player,<br/>in Assistant order"]
        P --> A
    end
    A -->|"last player finished"| R2(["next round"])
    A -->|"end condition"| EG(["EndGameState"])
```

Turn order within the Action phase is the order in which players played their
Assistant cards, lowest value first. `State.phase` holds the index of the player
currently acting; `TakeCloudState` advances it.

---

## The turn state machine

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Planning

    state "PlanningState" as Planning
    state "ActionState<br/>move students" as Action
    state "MoveMotherNatureState" as MoveMN
    state "TakeCloudState" as Cloud
    state "EndGameState" as End

    Planning --> Action: all Assistants played
    Action --> Action: student moved,<br/>quota not reached
    Action --> MoveMN: 3 (2P) / 4 (3P) students moved
    Action --> End: end condition
    MoveMN --> Cloud: Mother Nature moved,<br/>island resolved
    MoveMN --> End: no towers / ≤ 3 islands
    Cloud --> Action: next player (phase + 1)
    Cloud --> Planning: round complete
    Cloud --> End: bag empty / end condition
    End --> [*]
```

Each state implements three methods — `canChangeState()`, `executeCommand()` and
`generateCommand()` — so "what may happen next" is always a property of the current
state object rather than a global check. A character card can short-circuit any of
these via `State.checkCardEndGame()`.

---

## Planning phase

```mermaid
flowchart TD
    S(["PlanningState"]) --> FILL["refill every cloud from the bag"]
    FILL --> ASK["active player picks an Assistant"]
    ASK --> V{"already played by<br/>another player this round ?"}
    V -->|"yes, and player has<br/>an alternative"| REJ["ASSISTANT_ERROR /<br/>GUI_GET_ASSISTANT_REPEATING"]
    REJ --> ASK
    V -->|no| PLAY["Hand.use_cards(type)<br/>store LastValueAssistant + LastStepsAssistant"]
    PLAY --> MORE{"all players<br/>have played ?"}
    MORE -->|no| NEXT["setActivePlayer() → next player"]
    NEXT --> ASK
    MORE -->|yes| SORT["turn order = order of Assistant values"]
    SORT --> GO(["ActionState(0)"])
```

An Assistant carries two numbers, held by `AssistantType`: its **value**, which sets
turn order, and its **steps**, which cap how far Mother Nature may move this turn.

| Card   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| ------ | - | - | - | - | - | - | - | - | - | -- |
| Value  | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| Steps  | 1 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5  |
`Hand` remembers both as `LastValueAssistant` / `LastStepsAssistant`, because
`Character4` later needs to add 2 to the step allowance.

---

## Action phase

The active player does three things in order: move students, move Mother Nature, take
a cloud. In expert mode a character card may be played once per turn, at any of these
points.

```mermaid
flowchart TD
    A(["ActionState"]) --> CC{"play a character card ?<br/><i>expert mode, once per turn</i>"}
    CC -->|yes| COST{"wallet ≥ card cost ?"}
    COST -->|no| NOM["NOT_ENAUGH_MONEY /<br/>GUI_NOT_ENOUGH_COIN"] --> MOVE
    COST -->|yes| USE["UseCharacterCommand<br/>→ card.useCard(game, player)<br/>coin spent, card cost +1 from now on"] --> MOVE
    CC -->|no| MOVE

    MOVE["pick a student from the entrance"] --> DEST{"destination"}
    DEST -->|"dining room"| DR["addStudentToDiningRoom()<br/>assignProfessor() re-evaluated<br/>coin at the 3rd/6th/9th seat"]
    DEST -->|"an island"| ISL["Island.addStudent()"]
    DR --> Q{"moved 3 (2P) / 4 (3P)<br/>students yet ?"}
    ISL --> Q
    Q -->|no| MOVE
    Q -->|yes| MN(["MoveMotherNatureState"])

    MN --> STEPS{"steps ≤ LastStepsAssistant<br/>(+2 with Character4) ?"}
    STEPS -->|no| WRONG["MN_POSITION_ERROR /<br/>GUI_WRONG_STEPS"] --> MN
    STEPS -->|yes| WALK["Table.moveMotherNature(n)"]
    WALK --> NOENTRY{"island has a<br/>No Entry tile ?"}
    NOENTRY -->|yes| REMOVE["remove the tile,<br/>skip resolution"] --> TC
    NOENTRY -->|no| RES["resolve the island<br/>→ influence & conquest"]
    RES --> MERGE["mergeIsland() — join<br/>same-colour neighbours"]
    MERGE --> ENDQ{"no towers left or<br/>≤ 3 islands ?"}
    ENDQ -->|yes| EG(["EndGameState"])
    ENDQ -->|no| TC

    TC(["TakeCloudState"]) --> PICK["pick a cloud"]
    PICK --> EMPTY{"cloud empty ?"}
    EMPTY -->|yes| ERRC["ERROR_CLOUD /<br/>GUI_EMPTY_CLOUD"] --> PICK
    EMPTY -->|no| TAKE["students → entrance,<br/>cloud emptied"]
    TAKE --> LAST{"last player<br/>of the round ?"}
    LAST -->|no| NEXTP(["ActionState(phase + 1)"])
    LAST -->|yes| BAG{"bag exhausted or<br/>a player out of Assistants ?"}
    BAG -->|yes| EG
    BAG -->|no| NEWR(["PlanningState(0)"])
```

> **Implementation note.** The number of students a player must move is not a
> constant: `ActionState` reads it from `clouds.get(0).getSize()`, so the quota is
> whatever a cloud holds — 3 with two players, 4 with three. `canChangeState()` then
> detects completion by comparing the entrance's remaining count against
> `maxStudentsInWaiting - numStudents`.

### Professors

`Professors.assignProfessor(players)` runs after every change to a dining room. The
player with the most students of a colour holds that colour's professor. Ties leave
the professor where it is — **unless** `Character2` is in play, in which case
`Professors.card2` holds the name of the player who wins ties for the rest of the
turn.

---

## Influence and conquest

`Table.getInfluence()` then `Table.getPlayerMaxInfluence()`, run on the island where
Mother Nature stopped.

```mermaid
flowchart TD
    I(["resolve island under Mother Nature"]) --> LOOP["for each colour 0-4"]
    LOOP --> C9{"colour == card9 ?<br/><i>Character9 banned it</i>"}
    C9 -->|yes| SKIP["contributes nothing"]
    C9 -->|no| ADD["+1 influence per student of that colour,<br/>to the player holding its professor"]
    SKIP --> TOWERS
    ADD --> TOWERS

    TOWERS{"card6 active ?<br/><i>Character6: towers don't count</i>"}
    TOWERS -->|no| TADD["the island's current owner<br/>also gets + island size"]
    TOWERS -->|yes| TSKIP["towers ignored"]
    TADD --> C8
    TSKIP --> C8

    C8{"player == card8 ?<br/><i>Character8</i>"} -->|yes| PLUS2["+2 influence"]
    C8 -->|no| CMP
    PLUS2 --> CMP

    CMP{"a strict single maximum ?"}
    CMP -->|"no — tie"| NOCHANGE["return null:<br/>island unchanged"]
    CMP -->|yes| CONQ["winner takes the island"]
    CONQ --> RET["previous owner's towers<br/>returned: moveTower(+size)"]
    RET --> PLACE["winner places towers:<br/>moveTower(−size)"]
    PLACE --> MERGE["mergeIsland(): adjacent islands of the<br/>same colour merge, sizes and students combined"]
```

Influence is therefore *students of professors you hold on that island*, plus *the
island's size if you already own it*, plus *2 if you played Character8*, with one
colour possibly excluded by Character9 and tower influence possibly switched off by
Character6. A tie changes nothing.

> **Implementation note.** `Table.getInfluence()` allocates `int[3]` and indexes it by
> player position, so the influence array is sized for the 3-player maximum
> regardless of the actual player count.

---

## Coins and expert mode

Expert mode adds `Wallet` and the character cards.

| Event                                                      | Effect                       |
| ---------------------------------------------------------- | ---------------------------- |
| Game starts (expert)                                       | each player gets a `Wallet`  |
| A student fills the **3rd, 6th or 9th** seat of a dining-room colour | +1 coin — tracked per colour by `coin3[]`, `coin6[]`, `coin9[]` so each threshold pays once |
| Playing a character card                                   | −`card.getCoin()`            |
| A card's first use                                         | its cost rises by 1 permanently, via `getCoin() = coin + (firstUse ? 0 : 1)` |

---

## Character cards

All twelve are implemented in `characterCards2/`; three are drawn per expert game.
Base costs are from each card's `setCoin(...)`, and the effects below were read from
each `useCard()` implementation.

| Card           | Cost | Effect                                                                                                   | How it is implemented                          |
| -------------- | ---- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `Character1`   | 1    | Move 1 student from this card to an island, then draw a replacement from the bag                          | card holds 4 students, `bag.draw(1)` refills   |
| `Character2`   | 2    | This turn you take professors even when tied                                                              | `Professors.card2 = player name`               |
| `Character3`   | 3    | Resolve an island of your choice as if Mother Nature had stopped there                                    | moves the MN flag, resolves, moves it back     |
| `Character4`   | 1    | Mother Nature may move up to 2 extra islands                                                              | `LastStepsAssistant += 2`                      |
| `Character5`   | 2    | Place a No Entry tile; the next resolution there is skipped and the tile returns                          | `Island.NoEntryTiles = true`, 4 tiles on card  |
| `Character6`   | 3    | Towers do not count toward influence this turn                                                             | `Table.card6 = true`                           |
| `Character7`   | 1    | Swap up to 3 students between this card and your entrance                                                  | card holds 6 students                          |
| `Character8`   | 2    | You count as having 2 more influence this turn                                                              | `Table.card8 = player name`                    |
| `Character9`   | 3    | Choose a colour: it adds no influence this turn                                                             | `Table.card9 = colour index`                   |
| `Character10`  | 1    | Swap up to 2 students between your entrance and dining room                                                 | then `assignProfessor()` re-runs               |
| `Character11`  | 2    | Take 1 student from this card into your dining room, then draw a replacement                                | card holds 4 students                          |
| `Character12`  | 3    | Every player returns 3 students of a chosen colour from their dining room to the bag                        | loops all players, stops at 3 or when empty    |

Cards 1, 7 and 11 are the ones that carry students, and all three handle an exhausted
bag by setting `Game.studentFinished` and continuing with fewer students rather than
throwing — the last round is then played out short.

Each card also implements `undoEffect()`, so a card applied through
`UseCharacterCommand` can be rolled back like any other command.

---

## End of the game

```mermaid
flowchart TD
    CHK(["after every resolution and at<br/>the end of each round"]) --> T{"a player placed<br/>their last tower ?"}
    T -->|yes| END(["EndGameState"])
    T -->|no| I{"islands ≤ 3 ?"}
    I -->|yes| END
    I -->|no| B{"bag empty, or a player<br/>out of Assistant cards ?"}
    B -->|yes| FIN["finish the current round,<br/>then EndGameState"]
    B -->|no| CONT(["play on"])
    FIN --> END
    END --> WIN["winner"]
    WIN --> W1["a player placed their last tower → they win outright"]
    WIN --> W2["otherwise fewest towers remaining"]
    W2 --> W3["still tied → most professors held"]
```

Immediate end — checked by `State.checkCardEndGame()` after each resolution, so a
character card can trigger it mid-turn:

- a player has placed their **last tower**;
- **three or fewer islands** remain.

End after the current round completes, detected in `TakeCloudState`:

- the **bag is empty**;
- a player has played their **last Assistant card**.

`EndGameState.generateCommand()` decides the winner in three steps: any player whose
tower count has reached **0** wins outright; failing that the player with the
**fewest towers remaining** wins; and if that is still tied, the winner is whoever
**holds the most professors**. A tie surviving all three leaves several names in the
winners list.

`EndGameState` then produces an `EndGameCommand`, the server pushes a final
`GAME_UPDATED`, and the clients switch to their end-game view —
`EndGame_.fxml` in the GUI.
