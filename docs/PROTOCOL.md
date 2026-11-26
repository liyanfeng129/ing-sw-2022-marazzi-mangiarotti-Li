# Network protocol

The client/server protocol as implemented in `server/EriantysClientHandler.java`,
`client/`, `GUI/GuiMessageSender.java` and `model/Config.java`.

The original hand-in specification is
[`deliverables/Eryantis_Protocol Documentation.pdf`](../deliverables/Eryantis_Protocol%20Documentation.pdf);
this page documents what the code actually does.

- [Transport](#transport)
- [Message format](#message-format)
- [Two channels](#two-channels)
- [Request reference](#request-reference)
- [Server-pushed updates](#server-pushed-updates)
- [Sequences](#sequences)
- [Liveness: ping and AFK](#liveness-ping-and-afk)
- [Error and termination messages](#error-and-termination-messages)
- [Properties and limitations](#properties-and-limitations)

---

## Transport

| Property        | Value                                                                |
| --------------- | -------------------------------------------------------------------- |
| Transport       | TCP                                                                  |
| Server port     | **12345**, hard-coded                                                |
| Serialization   | Java object serialization (`ObjectOutputStream` / `ObjectInputStream`) |
| Connection life | **One request/response pair per connection**, then closed             |
| Client port     | Chosen by the client, registered with the server at login            |

Because every call opens a fresh socket, there is no session on the wire. The server
identifies a player by the **username carried in each request**, and remembers how to
reach them in a `Subscriber{userName, ipAddress, portNumber, lastAccessTime}` record.

---

## Message format

Every message in both directions is a serialized `ArrayList<Object>`.

```
ArrayList<Object>
  [0] String  — the tag: a constant from model.Config
  [1] …       — payload, positional, tag-dependent
```

The tag at index 0 is the whole dispatch key: `EriantysClientHandler.run()` reads
`(String) messages.get(0)` and `switch`es on it. Responses follow the same shape,
with a success tag at index 0 and the payload after it — typically a whole `Game` or
an `ArrayList<Game>`.

```java
// client side — client/EriantysCLIClientThread.java:557
ArrayList<Object> messages = new ArrayList<>();
messages.add(Config.GET_NEWEST_GAME);
messages.add(userName);
ArrayList<Object> response = responseFromServer(messages);
// response.get(0) == Config.GET_NEWEST_GAME_SUC
// response.get(1) == the Game
```

There is no envelope, version field, length prefix or correlation id: the request tag
and argument positions *are* the contract, and both ends must agree on the compiled
shape of every class that crosses the wire.

---

## Two channels

```mermaid
flowchart LR
    subgraph CL["Client process"]
        SEND["sender<br/>EriantysCLIClientThread · GuiMessageSender"]
        RECV["receiver thread<br/>UpdateReceiver · GuiListener<br/><b>ServerSocket(ownPort)</b>"]
    end

    subgraph SV["Server process"]
        LISTEN["<b>ServerSocket(12345)</b><br/>accept loop"]
        HANDLER["EriantysClientHandler"]
    end

    SEND -- "1. connect to 12345,<br/>send request, read response, close" --> LISTEN
    LISTEN --> HANDLER
    HANDLER -- "2. connect to subscriber ip:port,<br/>push update, close" --> RECV
```

1. **Request channel** — client → server, pull. The client opens a socket to
   `serverAddress:12345`, writes one `ArrayList<Object>`, reads one back, closes.
2. **Push channel** — server → client, reverse direction. The client runs its own
   `ServerSocket` and registers `ip:port` with the server at login; when a game
   changes, the handler opens a socket **to the client** and writes the new state.

The consequence is that clients must be *reachable* from the server, not merely able
to reach it — the same requirement as an FTP active-mode data channel. On a LAN this
works; behind NAT the push channel fails while requests still succeed.

---

## Request reference

All 20 cases handled by `EriantysClientHandler.run()`. Constant names are from
`model.Config`; the wire value of each is the string literal in that file.

### Connection and session

| Request                 | Payload                  | Success response                           | Notes                                       |
| ----------------------- | ------------------------ | ------------------------------------------ | ------------------------------------------- |
| `TRY_TO_CONNECT`        | —                        | `TRY_TO_CONNECT_SUC`                       | Reachability probe before login             |
| `USER_LOGGING`          | name, address, port      | `USER_LOGGED` · `USER_CREATED_AND_LOGGED` · `USER_ALREADY_LOGGED` | Registers the push endpoint |
| `LOG_OUT`               | name                     | `LOG_OUT_SUC`                              | Clears the login flag in `users.json`       |
| `CLIENT_PING_SERVER`    | name                     | `SERVER_IS_ON` · `CLIENT_SUB_NOT_EXISTING` | Refreshes `Subscriber.lastAccessTime`       |
| `CLIENT_RESUBSCRIBE`    | name, address, port       | `CLIENT_RESUBSCRIBE_SUC`                   | Re-registers after being evicted            |
| `Test_all_game_status`  | —                        | games, oldGames, subs                      | Debug hook; dumps server state, no tag      |

### Lobby

| Request                      | Payload              | Success response                      |
| ---------------------------- | -------------------- | ------------------------------------- |
| `CREATE_NORMAL_GAME_FOR_2`   | name, isCliClient    | `CREATE_NORMAL_GAME_FOR_2_SUC`        |
| `CREATE_NORMAL_GAME_FOR_3`   | name, isCliClient    | `CREATE_NORMAL_GAME_FOR_3_SUC`        |
| `CREATE_EXPERT_GAME_FOR_2`   | name, isCliClient    | `CREATE_EXPERT_GAME_FOR_2_SUC`        |
| `CREATE_EXPERT_GAME_FOR_3`   | name, isCliClient    | `CREATE_EXPERT_GAME_FOR_3_SUC`        |
| `SHOW_EXISTING_GAMES`        | name                 | `SHOW_EXISTING_GAMES_SUC` + `ArrayList<Game>` |
| `JOIN_ONE_GAME`              | creator, player      | `JOIN_ONE_GAME_SUC`                   |
| `GAME_START`                 | name                 | `GAME_START_SUC`                      |

### Persistence — resuming a game (FA3)

| Request                  | Payload               | Success response                          |
| ------------------------ | --------------------- | ----------------------------------------- |
| `RESUME_OLD_GAMES`       | name                  | `RESUME_OLD_GAMES_SUC` + the player's saved games |
| `SHOW_RESUMABLE_GAMES`   | name                  | `SHOW_RESUMABLE_GAMES_SUC`                |
| `RELOAD_AN_OLD_GAME`     | date, name            | `RELOAD_AN_OLD_GAME_SUC`                  |
| `JOIN_RESUMABLE_GAME`    | gameName, name        | `JOIN_RESUMABLE_GAME_SUC`                 |
| `GAME_OLD_START`         | name                  | `GAME_OLD_START_SUC`                      |

A saved game is identified by its **start timestamp** (`Game.gameStartingTime`,
`yyyy/MM/dd HH:mm:ss`), not by an id.

### Playing

| Request           | Payload           | Success response                   |
| ----------------- | ----------------- | ---------------------------------- |
| `COMMAND_EXECUTE` | the `Command`     | `COMMAND_EXECUTE_SUC`              |
| `GET_NEWEST_GAME` | name              | `GET_NEWEST_GAME_SUC` + `Game`     |

`COMMAND_EXECUTE` carries a **serialized `Command` object** — the client sends the
action itself, already populated with the player's inputs, and the server executes it
against the authoritative `Game`. `GET_NEWEST_GAME` exists so a client that missed a
push can pull the current state.

---

## Server-pushed updates

Sent by `EriantysClientHandler.gameUpdate(Game)` to every subscriber of the game,
each over its own short-lived socket.

| Tag                                      | Meaning                                       |
| ---------------------------------------- | --------------------------------------------- |
| `GAME_UPDATED`                           | A move was applied; payload is the new `Game` |
| `UPDATE_CREATOR_WAITING_ROOM`            | Lobby changed, for the player who created it  |
| `UPDATE_OTHER_WAITING_ROOM`              | Lobby changed, for everyone else              |
| `UPDATE_CREATOR_WAITING_ROOM_FOR_OLD_GAME` | Same, for a resumed game's lobby            |
| `UPDATE_OTHER_WAITING_ROOM_FOR_OLD_GAME`   | Same, for everyone else                     |
| `GAME_OVER`                              | The game is being torn down                   |

There is also a second vocabulary of in-game prompt tags — `REQ_ASSISTANT`,
`START_TURN`, `STUDENT_DESTINATION`, `MOVE_MN`, `REAQ_CLOUD`, `END_TURN`,
`END_GAME`, `REQ_PARAMS_CHARACTER`, `CHARACTER_STUDENT_MOVES`, `CHARACTER_MN_MOVES`,
`CHARACTER_CLOUD_MOVES` — plus validation replies the GUI surfaces directly:
`GUI_WRONG_STEPS`, `GUI_EMPTY_CLOUD`, `GUI_GET_ASSISTANT_REPEATING`,
`GUI_CHARACTER_ALREADY_USED`, `GUI_NOT_ENOUGH_COIN`, `ASSISTANT_ERROR`,
`MN_POSITION_ERROR`, `ERROR_CLOUD`, `NOT_ENAUGH_MONEY`.

---

## Sequences

### Login and subscription

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server :12345
    participant F as users.json

    C->>S: TRY_TO_CONNECT
    S-->>C: TRY_TO_CONNECT_SUC
    C->>C: start UpdateReceiver on ownPort
    C->>S: USER_LOGGING, name, ip, ownPort
    S->>F: read Users
    alt name unknown
        S->>F: add user, mark logged
        S-->>C: USER_CREATED_AND_LOGGED
    else known and free
        S->>F: mark logged
        S-->>C: USER_LOGGED
    else already logged in
        S-->>C: USER_ALREADY_LOGGED
    end
    S->>S: subscribeUser(name, ip, ownPort)
    C->>C: start PingSender
```

### Creating a table and starting

```mermaid
sequenceDiagram
    autonumber
    participant A as Creator
    participant B as Joiner
    participant S as Server

    A->>S: CREATE_EXPERT_GAME_FOR_2, name, isCli
    S->>S: new Game(expert, 2 players)
    S-->>A: CREATE_EXPERT_GAME_FOR_2_SUC

    B->>S: SHOW_EXISTING_GAMES, name
    S-->>B: SHOW_EXISTING_GAMES_SUC + games
    B->>S: JOIN_ONE_GAME, creator, name
    S-->>B: JOIN_ONE_GAME_SUC
    S->>A: UPDATE_CREATOR_WAITING_ROOM + Game
    S->>B: UPDATE_OTHER_WAITING_ROOM + Game

    A->>S: GAME_START, name
    S->>S: Game.startGame() — islands, clouds, 3 character cards,<br/>entrance 7, towers 8, state = PlanningState(0)
    S-->>A: GAME_START_SUC
    S->>A: GAME_UPDATED + Game
    S->>B: GAME_UPDATED + Game
```

### Playing a move

```mermaid
sequenceDiagram
    autonumber
    participant P as Active player
    participant O as Other players
    participant S as Server
    participant G as Game (server-side)

    P->>P: collect inputs — getData() on CLI,<br/>GUIGetData() on GUI
    P->>S: COMMAND_EXECUTE + Command
    S->>G: state.executeCommand() → command.execute(game)
    alt accepted
        G->>G: mutate model, append to commands,<br/>canChangeState() may swap State
        S-->>P: COMMAND_EXECUTE_SUC
        S->>P: GAME_UPDATED + Game
        S->>O: GAME_UPDATED + Game
        S->>S: saveGame(game) → gameRecord.bin
    else rejected
        S-->>P: error tag — ASSISTANT_ERROR,<br/>MN_POSITION_ERROR, ERROR_CLOUD…
    end
```

### Resuming a saved game

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant F as gameRecord.bin

    C->>S: RESUME_OLD_GAMES, name
    S->>F: read the saved games list
    S->>S: buildGamesInfoForAPLayer(games, name)
    S-->>C: RESUME_OLD_GAMES_SUC + your games
    C->>S: RELOAD_AN_OLD_GAME, startTimestamp, name
    S-->>C: RELOAD_AN_OLD_GAME_SUC
    Note over S: the other original players<br/>must rejoin the restored table
    C->>S: JOIN_RESUMABLE_GAME, gameName, name
    S-->>C: JOIN_RESUMABLE_GAME_SUC
    S->>C: UPDATE_*_WAITING_ROOM_FOR_OLD_GAME + Game
    C->>S: GAME_OLD_START, name
    S-->>C: GAME_OLD_START_SUC
```

---

## Liveness: ping and AFK

```mermaid
flowchart TD
    PS["PingSender<br/>client, every 5 s"] -->|CLIENT_PING_SERVER| SUB["Subscriber.lastAccessTime = now"]
    CS["checkSubs<br/>server, every 10 s"] --> Q1{"now − lastAccessTime<br/>> 10 s ?"}
    Q1 -->|yes| EV["evict subscriber<br/>GAME_OVER_CAUSE_ONE_IS_OFFLINE"]
    Q1 -->|no| OK1["keep"]

    AT["AFKTrigger<br/>client, 1 s tick"] -->|CLIENT_AFK_NOTIFYING| GA["Game.lastAccessTime"]
    AC["afkCheck<br/>server, every 10 s"] --> Q2{"now − Game.lastAccessTime<br/>> 6000 s ?"}
    Q2 -->|yes| END["end game<br/>GAME_OVER_CAUSE_AFK"]
    Q2 -->|no| OK2["keep"]
```

| Knob                                       | Value   | Effect when exceeded                               |
| ------------------------------------------ | ------- | -------------------------------------------------- |
| `PingSender` interval                      | 5 s     | —                                                  |
| `EriantysServer.pingNotResponseTimeOut`    | 10 s    | Subscriber evicted, their game ends for everyone   |
| `EriantysServer.AFKTimeOut`                | 6000 s  | Idle game ends with `GAME_OVER_CAUSE_AFK`          |
| `checkSubs` / `afkCheck` interval          | 10 s    | Detection granularity                              |

A client evicted for missing pings is not permanently locked out: it can recover with
`CLIENT_RESUBSCRIBE` after a `CLIENT_SUB_NOT_EXISTING` reply, which is how a brief
network blip is survived. The game it was in, however, has already been ended.

---

## Error and termination messages

| Tag                                | Raised when                                         |
| ---------------------------------- | --------------------------------------------------- |
| `USER_ALREADY_LOGGED`              | The username is already logged in                   |
| `CLIENT_SUB_NOT_EXISTING`          | A ping arrived from an unknown subscriber           |
| `GAME_OVER_CAUSE_ONE_IS_OFFLINE`   | A player stopped answering pings                    |
| `GAME_OVER_CAUSE_AFK`              | The game sat idle past `AFKTimeOut`                 |
| `GAME_OVER`                        | Generic teardown notice to subscribers              |
| `SERVER_CLOSE` / `SERVER_DOWN`     | Server shutting down / unreachable                  |
| `GUI_SENDER_ERROR`                 | The GUI's sender failed to complete a call          |

---

## Properties and limitations

**What the design gets right**

- The server is authoritative. A client cannot invent a legal move: it ships a
  `Command`, and the server's `State` decides.
- Pushing the full `Game` makes divergence between clients impossible.
- Short-lived connections mean a dropped socket is never a lost session — the
  `Subscriber` record is the session.
- CLI and GUI are genuinely interchangeable; `Player.cliClient` is the only
  concession, and it only affects how inputs are gathered.

**What it costs**

- **Java serialization is the schema.** Both ends must run identical model classes;
  there is no version negotiation, and `gameRecord.bin` saves break if a model class
  changes.
- **Full-state pushes don't scale.** Every move serializes the whole game, including
  the command log, to every player.
- **Clients must be inbound-reachable** for the push channel, which rules out NAT
  without port forwarding.
- **Tags are bare strings** in one flat `Config` class. A typo is a runtime
  `switch` miss, not a compile error, and the vocabulary carries its own history —
  `REAQ_CLOUD` and `NOT_ENAUGH_MONEY` are misspelled on the wire.
- **One player's disconnection ends the game for everyone**; there is no seat-hold or
  reconnect-into-a-running-game path.
- **Authentication is a username.** There is no password or token, so any client may
  claim any name that is not currently logged in.
