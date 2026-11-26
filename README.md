# Eriantys

A networked, multiplayer digital adaptation of the board game **Eriantys** (Cranio Creations), built as the final project (*Prova Finale*) for the **Software Engineering** course at **Politecnico di Milano**, academic year 2021/22.

Two or three players connect over TCP to an authoritative server. Each player runs either a terminal client or a JavaFX client — both speak the same protocol and can sit at the same table.

|                |                                                              |
| -------------- | ------------------------------------------------------------ |
| **Course**     | Ingegneria del Software, Politecnico di Milano, 2021/22       |
| **Group**      | PSP5                                                         |
| **Team**       | Leonardo Marazzi · Alessio Mangiarotti · Yanfeng Li           |
| **Language**   | Java (compiled at release 15)                                 |
| **GUI**        | JavaFX 17                                                     |
| **Transport**  | TCP sockets + Java object serialization                       |
| **Size**       | ~13 500 lines of Java across 83 classes, 50 unit tests        |

---

## Implemented scope

The feature set declared at hand-in was *"Regole complete + CLI + GUI + Socket + 3 FA"*:

| Requirement                | Status | Where                                                        |
| -------------------------- | ------ | ------------------------------------------------------------ |
| Complete game rules        | ✅      | `model/`, `state/`, `command/`                                |
| CLI client                 | ✅      | `client/`, `view/`                                            |
| GUI client                 | ✅      | `GUI/` (7 FXML scenes)                                        |
| Socket networking          | ✅      | `server/`, `threads/`                                         |
| **FA1** Character cards    | ✅      | `characterCards2/` — all 12 cards                             |
| **FA2** Multiple games     | ✅      | server holds a list of concurrent games                       |
| **FA3** Persistence        | ✅      | `gameRecord.bin` + `users.json`, games resumable after a restart |

---

## Documentation

| Document                               | What it covers                                                                 |
| -------------------------------------- | ------------------------------------------------------------------------------ |
| **[Architecture](docs/ARCHITECTURE.md)** | Package structure, UML class diagrams, the MVC / Command / State / Observer patterns, threading model |
| **[Game flow](docs/GAME-FLOW.md)**       | Rules as implemented, the round/turn state machine, influence and conquest, all 12 character cards |
| **[Protocol](docs/PROTOCOL.md)**         | Wire format, all 20 request types, server-push updates, ping/AFK, reconnection and resume, sequence diagrams |

The original hand-in PDFs are kept in [`deliverables/`](deliverables/): the UML model, the protocol specification, and the peer reviews given and received.

---

## Architecture at a glance

```mermaid
flowchart LR
    subgraph clients["Clients"]
        CLI["CLI client<br/>EriantysCLIClient"]
        GUI["JavaFX client<br/>GUI.Main"]
    end

    subgraph server["Server — port 12345"]
        ACC["EriantysServer<br/>accept loop"]
        H["EriantysClientHandler<br/>one thread per request"]
        W["Watchdog threads<br/>afkCheck · checkSubs"]
    end

    subgraph domain["Domain — single source of truth"]
        G["Game"]
        S["State machine"]
        C["Commands"]
        M["Model<br/>Table · Players · Bag"]
    end

    STORE[("users.json<br/>gameRecord.bin")]

    CLI -- "request / response" --> ACC
    GUI -- "request / response" --> ACC
    ACC --> H
    H --> G
    G --> S
    S --> C
    C --> M
    H -- "push update to subscriber port" --> clients
    W -- "drop stale games" --> G
    H <--> STORE
```

The server owns every `Game`. Clients never mutate game state directly: they send a request, the server turns it into a `Command`, the active `State` validates and executes it, and the resulting `Game` object is serialized back to **all** subscribed players. See [Architecture](docs/ARCHITECTURE.md) for the detail.

---

## Requirements

- **JDK 17** (the code targets release 15; JavaFX 17 artifacts are resolved by Maven)
- **Maven 3.6+**
- A desktop environment for the JavaFX client. The server and the CLI client run headless.

## Build

```bash
mvn clean compile          # compile
mvn test                   # run the 50 unit tests
mvn dependency:copy-dependencies -DoutputDirectory=target/deps
```

## Run

Start the server first. It prints the LAN address clients should connect to.

```bash
# 1 — server (listens on TCP 12345)
java -cp "target/classes:target/deps/*" it.polimi.ingsw.server.EriantysServer

# 2 — a terminal client, one per player
java -cp "target/classes:target/deps/*" it.polimi.ingsw.client.EriantysCLIClient

# 3 — or a JavaFX client, one per player
java --module-path target/deps --add-modules javafx.controls,javafx.fxml \
     -cp "target/classes:target/deps/*" it.polimi.ingsw.GUI.Main
```

| Entry point                             | Role          |
| --------------------------------------- | ------------- |
| `it.polimi.ingsw.server.EriantysServer` | Game server   |
| `it.polimi.ingsw.client.EriantysCLIClient` | Terminal client |
| `it.polimi.ingsw.GUI.Main`              | JavaFX client |

Each client also **opens a listening socket of its own** and registers that address with the server, which is how it receives pushed game updates. Clients therefore need to be reachable from the server — on the same LAN, or with the relevant port forwarded.

---

## Project layout

```
src/main/java/it/polimi/ingsw/
├── model/              # Game state: Game, Table, Island, Cloud, Bag, Player, PlayerBoard…
├── state/              # Round/turn state machine: Planning → Action → MoveMN → TakeCloud → EndGame
├── command/            # One command per player action, each undoable
├── characterCards2/    # The 12 expert-mode character cards
├── server/             # Accept loop, per-request handler, subscriber registry, persistence
├── client/             # CLI client, update receiver, user registry
├── view/               # ANSI terminal rendering
├── GUI/                # JavaFX application, 7 scenes with controllers
└── threads/            # PingSender, AFKTrigger

src/main/resources/it/polimi/ingsw/
├── GUI/                # FXML scenes and image assets
└── server/storage/     # users.json, gameRecord.bin, welcome.txt

src/test/java/          # JUnit 5 tests, concentrated on the model
deliverables/           # Original hand-in PDFs (UML, protocol, peer reviews)
docs/                   # The documentation listed above
```

---

## Tests

50 JUnit 5 tests, mostly covering the model layer — `Bag`, `Island`, `Cloud`, `Table`, `PlayerBoard`, `Hand`, `Assistant`, `Professors`, `Wallet`, `Game` — plus `EndGameState`.

```bash
mvn test
```

Note that `maven-surefire-plugin` is configured with `<testFailureIgnore>true</testFailureIgnore>`, so a failing test will **not** fail the build. Read the surefire report rather than the exit code.

---

## Known issues and limitations

These are real defects in the hand-in, recorded here rather than hidden:

- **`mvn package` does not produce runnable jars.** The `maven-shade-plugin` configuration in `pom.xml` is left over from a different project template: it writes `deliverables/jar/MasterOfRenaissance.jar` / `MasterOfRenaissanceServer.jar` and declares main classes `it.polimi.ingsw.ServerApp` and `it.polimi.ingsw.ClientApp`, **neither of which exists** in this codebase. The real entry points are listed above. The jars submitted for the presentation were assembled outside this configuration.
- **Build artifacts are not tracked.** The original archive shipped two ~100 MB jars under `deliverables/jar/`; they have been removed from the repository and its history, since they are generated from this source. `.gitignore` ignores `*.jar`.
- **The server port is hard-coded** to `12345` in `EriantysServer`, `GuiMessageSender`, `UpdateReceiver`, `PingSender` and `AFKTrigger`.
- **Persistence paths are relative** to the working directory (`Config.PATH_FROM_CONTENT_ROOT1`), so the server must be started from the repository root to find `src/main/resources/it/polimi/ingsw/server/storage/`.
- **An abandoned game expires after 6000 seconds** of inactivity (`EriantysServer.AFKTimeOut`), and a client that stops answering pings for 10 seconds is dropped, ending the game for everyone in it.
- `client/test.java` and `client/test2.java` are development scratch files, not tests.
- A few model identifiers carry the game's misspelling (*Eryantis*) or Italian naming (`waitingRoom` is the board's *Entrance*).

---

## Credits

Eriantys is a board game designed by Leo Colovini and published by **Cranio Creations**. This is a non-commercial student implementation; all game artwork under `src/main/resources/it/polimi/ingsw/GUI/Image/` belongs to Cranio Creations and is used here for an academic exercise only.
