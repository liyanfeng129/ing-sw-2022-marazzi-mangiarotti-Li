# Architecture

How Eriantys is put together: the layers, the four design patterns that carry the
design, the class structure of each package, and the threading model.

- [Layering](#layering)
- [Design patterns](#design-patterns)
- [Package map](#package-map)
- [The model](#the-model)
- [Commands](#commands)
- [The state machine](#the-state-machine)
- [Character cards](#character-cards)
- [Server](#server)
- [Clients](#clients)
- [Threading model](#threading-model)
- [Persistence](#persistence)

---

## Layering

The project follows **MVC** with the model held server-side and clients reduced to
rendering plus input collection.

```mermaid
flowchart TB
    subgraph V["View — per client"]
        CLI["view.Cli<br/><i>ANSI terminal rendering</i>"]
        FX["GUI.*Controller<br/><i>7 JavaFX scenes</i>"]
    end

    subgraph CTRL["Controller — server-side"]
        ST["state.State<br/><i>whose turn, what is legal now</i>"]
        CMD["command.Command<br/><i>one player action</i>"]
    end

    subgraph MOD["Model — server-side, authoritative"]
        GAME["model.Game"]
        TBL["model.Table"]
        PL["model.Player"]
    end

    V -- "request over TCP" --> CTRL
    CTRL -- "mutates" --> MOD
    MOD -- "whole Game serialized back" --> V
```

The model is the unit of transport as well as the unit of truth: after any accepted
action the server serializes the entire `Game` object and pushes it to every
subscribed player, who re-renders from it. There is no delta protocol and no
client-side copy of the rules.

That choice makes desynchronization impossible by construction, at the cost of
sending the full game state on every move.

---

## Design patterns

| Pattern                | Where                                | What it buys                                                                                   |
| ---------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **MVC**                | `model` / `state`+`command` / `view`+`GUI` | Two interchangeable front-ends over one rule engine                                       |
| **State**              | `state.State` and its 5 subclasses   | Each phase answers *what is legal now* and *when does the phase end*, so turn order lives in one place rather than in scattered `if`s |
| **Command**            | `command.Command` and its 6 subclasses | Player actions are objects: collected (`getData`), validated, executed, undone (`undo`), and logged in `Game.commands` |
| **Observer / subscriber** | `server.Subscriber` + `client.UpdateReceiver` | The server pushes state changes to clients instead of clients polling for them       |
| **Template Method**    | `CharacterCard`, `Command`, `State`  | Fixed lifecycle in the abstract class, per-variant behaviour in the subclass                    |

---

## Package map

| Package             | Files | LOC   | Responsibility                                                      |
| ------------------- | ----- | ----- | ------------------------------------------------------------------- |
| `model`             | 18    | 1 907 | Game state and rules data; every class is `Serializable`            |
| `GUI`               | 22    | 4 559 | JavaFX application, scenes, controllers, network glue for the GUI    |
| `characterCards2`   | 13    | 1 394 | The 12 expert-mode cards behind one abstract base                   |
| `client`            | 8     | 1 385 | CLI client, push receiver, local user registry                      |
| `server`            | 4     | 1 114 | Accept loop, request handler, subscriber registry, file persistence |
| `command`           | 7     | 908   | One class per player action                                         |
| `state`             | 6     | 606   | Round and turn state machine                                        |
| `view`              | 2     | 395   | ANSI colour terminal rendering                                      |
| `threads`           | 2     | 151   | Keep-alive and AFK detection                                        |

---

## The model

`Game` is the aggregate root — the object that gets serialized across the wire and
to disk.

```mermaid
classDiagram
    class Game {
        -ArrayList~Player~ players
        -int n_Player
        -boolean expertMode
        -Table table
        -Professors professors
        -boolean gameStarted
        -ArrayList~Command~ commands
        -State gameState
        -ArrayList~Player~ turnList
        -UseCharacterCommand usedCharacter
        -String gameStartingTime
        +startGame()
        +changeGameState(State)
        +findPlayerByName(String) Player
        +getLastCommand() Command
        +updateLastAccessTime()
    }

    class Table {
        -ArrayList~Island~ Islands
        -ArrayList~Cloud~ clouds
        -ArrayList~CharacterCard~ characterCards
        -Bag bag
        -boolean card6
        -String card8
        -int card9
        +tableInit(ArrayList~Cloud~)
        +initCharacter()
        +mergeIsland()
        +moveMotherNature(int)
        +getMotherNatureIndex() int
        +getInfluence(Game, Professors) int[]
        +getPlayerMaxInfluence(Game) Player
    }

    class Player {
        -String name
        -Mage mage
        -PlayerBoard pb
        -Hand hand
        -Wallet wallet
        -TowerColor towerColor
        -boolean update
        -boolean cliClient
    }

    class PlayerBoard {
        -int[] diningRoom
        -int[] waitingRoom
        -TowerColor tower
        -int n_tower
        -Boolean[] profHolder
        -int maxStudentsInWaiting
        -boolean[] coin3
        -boolean[] coin6
        -boolean[] coin9
        +addStudentToDiningRoom(int)
        +takeStudentFromWaitingRoom(int)
        +moveTower(int)
    }

    class Island {
        -int[] students
        -boolean mother_nature
        -int size
        -TowerColor towerColor
        -boolean NoEntryTiles
        +addStudent(int)
        +mergeStudents(int[])
        +IncreasingSize(int)
    }

    class Cloud {
        -int size
        -int[] students
        +setCloud(int)
        +emptyCloud()
    }

    class Bag {
        -int[] students
        -int N_students
        +bagSet1() int[]
        +draw(int) int[]
        +addStudentToBag(int)
    }

    class Hand {
        -ArrayList~Assistant~ List_cards
        -int N_cards
        -int LastStepsAssistant
        -int LastValueAssistant
        +use_cards(AssistantType)
    }

    class Assistant {
        -AssistantType type
        -Mage mage
        +getNum() int
        +getSteps() int
    }

    class Professors {
        -Mage[] List_professors
        -String card2
        +assignProfessor(ArrayList~Player~)
    }

    class Wallet {
        -int Saving
        +addCoin(int)
        +removeCoin(int)
    }

    Game "1" *-- "2..3" Player
    Game "1" *-- "1" Table
    Game "1" *-- "1" Professors
    Game "1" o-- "1" State
    Game "1" o-- "*" Command
    Player "1" *-- "1" PlayerBoard
    Player "1" *-- "1" Hand
    Player "1" *-- "1" Wallet
    Hand "1" *-- "*" Assistant
    Table "1" *-- "12" Island
    Table "1" *-- "2..3" Cloud
    Table "1" *-- "1" Bag
    Table "1" o-- "3" CharacterCard
```

### Representation choices worth knowing

- **Students are counts, not objects.** Everywhere a group of students appears —
  island, cloud, entrance, dining room, bag — it is an `int[5]` indexed by colour,
  following `SType{RED, YELLOW, PINK, BLUE, GREEN}`. `students[2] == 3` means three
  pink students. This keeps the model small and `Serializable` but means a colour is
  an array index rather than a type, so an out-of-range index is a runtime bug rather
  than a compile error.
- **`waitingRoom` is the board's *Entrance***, and `diningRoom` is the *Dining Room*.
  The naming is a translation artefact and is used consistently.
- **Mother Nature is a flag on `Island`**, not a position field on `Table`;
  `getMotherNatureIndex()` scans the island list for it.
- **A player's identity is their name.** Lookups go through
  `Game.findPlayerByName(String)`; there is no player id.
- **Three card effects are flags on `Table`** rather than state on the card:
  `card6` (towers do not count), `card8` (this player gets +2), `card9` (this colour
  counts for nothing). `Professors.card2` similarly holds the name of the player who
  wins professor ties this turn.

### Exceptions

`EriantysExceptions` is an abstract checked exception; `InnerExceptions` is a holder
class containing the twelve concrete ones as static nested classes —
`EmptyBag`, `NoMotherNatureException`, `NotEnoughStudentsInBagException`,
`InvalidPlayerNumberException`, `PlanningStateError`, `CharacterCardError` and so on.

---

## Commands

Every player action is a `Command`. The abstract base fixes the lifecycle; each
subclass fills in four methods.

```mermaid
classDiagram
    class Command {
        <<abstract>>
        -Game game
        -String username
        -String msg
        -boolean dataGathered
        -boolean cliClient
        +getData() void
        +GUIGetData(ArrayList~Object~) String
        +execute(Game) boolean
        +undo(Game) void
        +addCoin(Player)
        +getInput() int
    }

    class GetAssistantCommand
    class MoveStudentFromWaitingRoomCommand
    class MoveMotherNatureCommand
    class SelectCloudCommand
    class UseCharacterCommand {
        -CharacterCard card
    }
    class EndGameCommand

    Command <|-- GetAssistantCommand
    Command <|-- MoveStudentFromWaitingRoomCommand
    Command <|-- MoveMotherNatureCommand
    Command <|-- SelectCloudCommand
    Command <|-- UseCharacterCommand
    Command <|-- EndGameCommand
```

| Method                   | Called by          | Purpose                                                      |
| ------------------------ | ------------------ | ------------------------------------------------------------ |
| `getData()`              | CLI path           | Prompt on the terminal until the input is valid              |
| `GUIGetData(inputs)`     | GUI path           | Validate inputs already collected by a controller; returns a message key such as `GUI_WRONG_STEPS` |
| `execute(Game)`          | the current `State` | Apply the action to the model                                |
| `undo(Game)`             | character cards    | Roll the action back                                         |

The split between `getData` and `GUIGetData` is why the same command serves both
front-ends: the CLI blocks on a `Scanner`, the GUI hands over an
`ArrayList<Object>` already gathered from clicks, and from `execute` onward the two
paths are identical.

`Game.commands` keeps the executed commands, which is what makes the last action
describable to clients (`Command.msg`) and undoable.

---

## The state machine

`State` answers two questions for the phase it represents: *is this phase over*
(`canChangeState`) and *what happens on the next input* (`executeCommand`,
`generateCommand`). `State.phase` carries the index of the player currently acting.

```mermaid
classDiagram
    class State {
        <<abstract>>
        -Game game
        -int phase
        +canChangeState() boolean
        +executeCommand() void
        +generateCommand() Command
        +checkCardEndGame() boolean
    }

    class PlanningState {
        +addCard(Assistant)
        +setActivePlayer()
    }
    class ActionState {
        -boolean onIsland
        -boolean characterCardUsed
        -int characterIndex
    }
    class MoveMotherNatureState {
        -boolean can
        -boolean gameEnded
    }
    class TakeCloudState {
        -boolean can
    }
    class EndGameState

    State <|-- PlanningState
    State <|-- ActionState
    State <|-- MoveMotherNatureState
    State <|-- TakeCloudState
    State <|-- EndGameState
```

Transitions, exactly as implemented in
`PlanningState:32`, `ActionState:42,53`, `MoveMotherNatureState:40,75,77`,
`TakeCloudState:37,66,68,73,75,80`:

```mermaid
stateDiagram-v2
    [*] --> PlanningState: Game.startGame()

    PlanningState --> ActionState: all Assistants played, enter ActionState(phase 0)

    ActionState --> MoveMotherNatureState: 3 (2P) or 4 (3P) students moved
    ActionState --> EndGameState: end condition met

    MoveMotherNatureState --> TakeCloudState: Mother Nature moved and island resolved
    MoveMotherNatureState --> EndGameState: no towers left or 3 or fewer islands

    TakeCloudState --> ActionState: more players this round, ActionState(phase + 1)
    TakeCloudState --> PlanningState: round complete, PlanningState(phase 0)
    TakeCloudState --> EndGameState: bag empty or end condition met

    EndGameState --> [*]
```

`checkCardEndGame()` lives on the base class because a character card can end the
game mid-phase: it is true as soon as a player has no towers left or at most three
islands remain.

---

## Character cards

All twelve cards of the expert game are implemented. Three are drawn at random per
expert game by `Table.initCharacter()`.

```mermaid
classDiagram
    class CharacterCard {
        <<abstract>>
        -int coin
        -String msg
        -boolean firstUse
        -boolean dataGathered
        -int N_card
        +useCard(Game, Player) boolean
        +undoEffect(Game, Player) boolean
        +getData(Game, boolean) boolean
        +GUIGetData(ArrayList~Object~) String
        +name() String
        +getCoin() int
    }

    CharacterCard <|-- Character1
    CharacterCard <|-- Character2
    CharacterCard <|-- Character3
    CharacterCard <|-- Character4
    CharacterCard <|-- Character5
    CharacterCard <|-- Character6
    CharacterCard <|-- Character7
    CharacterCard <|-- Character8
    CharacterCard <|-- Character9
    CharacterCard <|-- Character10
    CharacterCard <|-- Character11
    CharacterCard <|-- Character12
```

`getCoin()` returns `coin + (firstUse ? 0 : 1)`, which is how the rule *"a card costs
one coin more after its first use"* is expressed without mutating the base price.

Cards reach the model through `UseCharacterCommand`, so a card effect is applied
inside the same command pipeline as an ordinary move and can be rolled back with
`undoEffect`. See [Game flow](GAME-FLOW.md#character-cards) for each card's effect.

---

## Server

```mermaid
classDiagram
    class EriantysServer {
        <<main>>
        -ArrayList~Game~ games
        -ArrayList~Game~ oldGames
        -ArrayList~Subscriber~ subs
        -int AFKTimeOut
        -int pingNotResponseTimeOut
        +main(String[])
        -afkCheck()
        -checkSubs()
        -notifySubs_GameOver(Game, String)
        -logOutAll()
    }

    class EriantysClientHandler {
        <<Thread>>
        -Socket client
        -ObjectInputStream ois
        -ObjectOutputStream oos
        +run()
        -gameUpdate(Game)
        -saveGame(Game)
        -joinAGame(String, String, boolean)
        -createGameFor2(String, boolean)
        -logging(String, String, int)
        -subscribeUser(String, String, int)
    }

    class Subscriber {
        -String userName
        -String ipAddress
        -int portNumber
        -LocalDateTime lastAccessTime
    }

    class Methods {
        +getLocalHostLANAddress() InetAddress
        +fileBin2Object(String) Object
        +Object2fileBin(String, Object)
    }

    EriantysServer "1" o-- "*" EriantysClientHandler
    EriantysServer "1" o-- "*" Subscriber
    EriantysServer ..> Methods
```

`EriantysServer.main` opens `ServerSocket(12345)`, prints the LAN address, and loops
on `accept()`, starting one `EriantysClientHandler` thread per accepted connection.
A connection carries **one** request/response pair and is then closed, so the handler
is short-lived; the long-lived relationship between a player and the server is the
`Subscriber` entry, not a socket.

Two daemon loops run alongside, both ticking every 10 seconds:

- `checkSubs()` — drops subscribers that have not pinged within
  `pingNotResponseTimeOut` (10 s) and ends their games with
  `GAME_OVER_CAUSE_ONE_IS_OFFLINE`.
- `afkCheck()` — ends games untouched for longer than `AFKTimeOut` (6000 s) with
  `GAME_OVER_CAUSE_AFK`.

---

## Clients

Both front-ends are built the same way: a **sender** that performs
request/response calls, and a **receiver thread** that owns a `ServerSocket` and
waits for the server to push.

| Concern              | CLI                            | GUI                                 |
| -------------------- | ------------------------------ | ----------------------------------- |
| Entry point          | `client.EriantysCLIClient`     | `GUI.Main` → `GUI.HomeApplication`  |
| Main loop            | `EriantysCLIClientThread`      | JavaFX application thread           |
| Sending              | inline in the client thread    | `GUI.GuiMessageSender`              |
| Receiving pushes     | `client.UpdateReceiver`        | `GUI.GuiListener`                   |
| Rendering            | `view.Cli` + `view.Color`      | 7 FXML scenes + controllers         |

### GUI scene graph

Scene names come from `GUI.FxmlNames`; the edges are the `switchScene` calls in the
controllers.

```mermaid
flowchart TD
    HOME["home.fxml<br/><i>login</i>"] --> SL["start_load.fxml<br/><i>new game or resume</i>"]
    SL --> GSU["game_set_up.fxml<br/><i>players, expert mode</i>"]
    SL --> LG["load_game.fxml<br/><i>pick a saved game</i>"]
    GSU --> PWR["PlayerWaitingRoom.fxml<br/><i>lobby</i>"]
    LG --> PWR
    PWR --> GB["GameBoard.fxml<br/><i>the table</i>"]
    GB --> EG["EndGame_.fxml"]
    PWR --> EG
    GSU --> EG
    LG --> EG
    EG --> HOME
    EG --> SL
    GB --> HOME
```

`GameBoardController` is where the GUI's weight sits — ~2 600 lines wiring every
island, cloud, player board and character card to clicks, and translating them into
`GUIGetData` inputs.

---

## Threading model

```mermaid
sequenceDiagram
    participant C as Client process
    participant PS as PingSender<br/>(client thread)
    participant UR as UpdateReceiver<br/>(client ServerSocket)
    participant S as EriantysServer<br/>accept loop
    participant H as ClientHandler<br/>(one per request)
    participant WD as Watchdogs<br/>(2 server threads)

    C->>S: TRY_TO_CONNECT
    S->>H: start()
    H-->>C: TRY_TO_CONNECT_SUC
    C->>S: USER_LOGGING + ip + port
    S->>H: start()
    H->>H: subscribeUser(name, ip, port)
    H-->>C: USER_LOGGED
    activate PS
    loop every 5 s
        PS->>S: CLIENT_PING_SERVER
        S-->>PS: SERVER_IS_ON
    end
    activate UR
    Note over UR: blocks on accept()
    H->>UR: push GAME_UPDATED + Game
    UR->>C: re-render
    loop every 10 s
        WD->>WD: checkSubs / afkCheck
    end
    deactivate PS
    deactivate UR
```

Threads in play:

| Thread                     | Lives in | Cadence         | Job                                                        |
| -------------------------- | -------- | --------------- | ---------------------------------------------------------- |
| accept loop                | server   | continuous      | One `EriantysClientHandler` per connection                  |
| `EriantysClientHandler`    | server   | per request     | Handle one request, answer, push updates, exit              |
| `checkSubs` / `afkCheck`   | server   | 10 s            | Evict dead subscribers and stale games                      |
| `UpdateReceiver` / `GuiListener` | client | continuous | Own a `ServerSocket`, apply pushed `Game` objects           |
| `PingSender`               | client   | 5 s             | Prove the client is alive                                   |
| `AFKTrigger`               | client   | 1 s tick        | Notice a human who has stopped playing and tell the server  |

Shared mutable state on the server is `games`, `oldGames` and `subs`, guarded by
`synchronized` blocks on those lists and on `Subscriber`; `Game` guards its own
mutators with `synchronized` methods. There is no lock ordering discipline and no
executor — the concurrency is deliberately coarse: one request at a time per
connection, short critical sections around the shared lists.

---

## Persistence

Two files under `src/main/resources/it/polimi/ingsw/server/storage/`:

| File             | Format                     | Written by                     | Holds                                        |
| ---------------- | -------------------------- | ------------------------------ | -------------------------------------------- |
| `users.json`     | JSON (Gson / Jackson)      | `object2FileJason`             | `Users` — known players and their login state |
| `gameRecord.bin` | Java object serialization  | `Methods.Object2fileBin`       | `ArrayList<Game>` — finished and suspended games |

This is what makes **FA3** work: because every model class is `Serializable`, a whole
`Game` — table, boards, hands, state machine and command log — round-trips to
`gameRecord.bin` and can be resumed later through `RELOAD_AN_OLD_GAME`. It also means
the save format is tied to the compiled class shapes: changing a model class
invalidates existing saves.

Both paths are relative to the process working directory
(`Config.PATH_FROM_CONTENT_ROOT1`), so the server expects to be started from the
repository root.
