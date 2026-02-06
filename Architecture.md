# Architecture

## Startup Sequence

`main.cpp` boot flow:

1. Set platform environment variables.
2. Parse CLI options.
3. Create `Application`.
4. Run `AppInitializer` sequence:
   - logging
   - settings
   - database
   - USB monitor + DB refresh
   - XML-RPC server object
   - robot controller object
   - audio manager
   - auto-updater
5. Create and show `MainWindow`.

```mermaid
sequenceDiagram
    participant M as "main.cpp"
    participant A as "Application"
    participant I as "AppInitializer"
    participant W as "MainWindow"

    M->>M: "Setup environment and parse CLI"
    M->>A: "Create application object"
    A->>I: "initialize()"
    I->>I: "Logging"
    I->>I: "Settings"
    I->>I: "Database"
    I->>I: "USB monitor"
    I->>I: "XML-RPC and robot/audio/updater"
    I-->>A: "Initialization complete"
    A->>W: "Create and wire UI"
    A->>W: "Show and run event loop"
```

## Main Modules

- `core/`: app lifecycle, shared state, startup coordination
- `config/`: defaults and `settings.json` access
- `database/`: SQLite schema, load/save/filter plan data
- `system/`: `.rob` parsing, USB monitoring, update system
- `network/`: XML-RPC server and method handlers
- `robot/`: UR dashboard communication and status parsing
- `audio/`: playback queue and safety monitor
- `ui/`: Qt UI and operation workflows

```mermaid
flowchart LR
    UI["UI Layer"]
    Core["Core Layer"]
    Config["Config Layer"]
    DB["Database Layer"]
    System["System Layer"]
    Net["Network Layer"]
    Robot["Robot Layer"]
    Audio["Audio Layer"]

    UI --> Core
    Core --> Config
    Core --> DB
    Core --> System
    UI --> Net
    UI --> Robot
    UI --> Audio
    Net --> DB
    Net --> Core
    Robot --> Core
    Audio --> Robot
```

## Runtime Data Flow

1. `.rob` files are parsed (`RobFileParser`).
2. Parsed data is stored in SQLite (`DatabaseManager`).
3. UI loads selected plan and updates global runtime state.
4. Robot requests values over XML-RPC.
5. Server returns pallet/package/layer/position/scanner data.

```mermaid
flowchart LR
    Rob[".rob Files"] --> Parser["RobFileParser"]
    Parser --> Db["SQLite (paletten.db)"]
    Db --> Ui["MainWindow"]
    Ui --> State["GlobalState"]
    Robot["UR Robot"] --> Rpc["XML-RPC Server"]
    Rpc --> State
    Rpc --> Robot
```

## Concurrency Notes

- Qt event loop drives UI and network objects.
- Robot status monitor runs in dedicated thread.
- USB database refresh is asynchronous (`QtConcurrent`).
- Safety monitoring uses periodic timer checks.

---
[← Previous: XML-RPC API](XML-RPC-API) | [Home](Home) | [Next: Troubleshooting →](Troubleshooting)
