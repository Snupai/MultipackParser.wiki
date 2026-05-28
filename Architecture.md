# Architecture

The rewrite is organized under the `multipack` namespace and uses Qt objects, signals, slots, and RAII-style ownership. The UI runs on the Qt main thread; network, robot, monitoring, and audio work are coordinated through Qt events and timers.

## Startup Sequence

`main.cpp` boot flow:

1. Set platform environment variables.
2. Parse CLI options.
3. Create `core::Application`.
4. Run `core::AppInitializer`.
5. Create and wire `ui::MainWindow`.
6. Show the main window and enter the Qt event loop.

`AppInitializer::initialize()` runs:

| Progress | Step | Fatal on failure |
|---:|---|---|
| 5% | Initialize logging | Yes |
| 15% | Load settings | Yes |
| 30% | Open/create database | Yes |
| 40% | Start USB monitor and refresh database from USB | No |
| 50% | Register and start XML-RPC server | No |
| 70% | Connect robot Dashboard client | No |
| 85% | Initialize audio | No |
| 90% | Initialize auto-updater | No |
| 100% | Show main window | Yes |

```mermaid
sequenceDiagram
    participant M as "main.cpp"
    participant A as "Application"
    participant I as "AppInitializer"
    participant W as "MainWindow"

    M->>M: "Setup environment and parse CLI"
    M->>A: "Create application object"
    A->>I: "initialize()"
    I->>I: "Logging, settings, database"
    I->>I: "USB, XML-RPC, robot, audio, updater"
    I-->>A: "Initialization complete"
    A->>W: "Create and wire UI"
    A->>W: "Show and run event loop"
```

## Main Modules

| Path | Responsibility |
|---|---|
| `src/core`, `include/multipack/core` | Application lifecycle, initialization, global state, CLI parsing. |
| `src/ui`, `include/multipack/ui` | Qt widgets, dialogs, visualization, operator interaction. |
| `src/database`, `include/multipack/database` | SQLite schema, palette persistence, query helpers. |
| `src/network`, `include/multipack/network` | Built-in HTTP/XML-RPC server and robot method handlers. |
| `src/robot`, `include/multipack/robot` | Universal Robots Dashboard Server client and polling. |
| `src/system`, `include/multipack/system` | USB monitoring, `.rob` parsing, file operations, updates. |
| `src/audio`, `include/multipack/audio` | Audio playback, queueing, safety warnings. |
| `src/config`, `include/multipack/config` | Runtime settings and logging. |
| `src/message`, `include/multipack/message` | Status and message handling. |
| `src/utils`, `include/multipack/utils` | Validation, string, and socket helpers. |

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
    Net --> Core
    Net --> DB
    Robot --> Core
    Audio --> Robot
```

## Global State

`core::GlobalState` is the live bridge between UI state, loaded palette data, robot state, and XML-RPC responses. It stores palette/package/layer data, current file metadata, robot connection state, UR20 active-palette state, scanner state, clamp state, scanner overrides, label inversion, and current layer.

The XML-RPC server checks `GlobalState::hasLoadedData()` before serving operational methods. Data is ready only when a current file name is set and the number of layers is greater than zero.

## Runtime Data Flow

```mermaid
flowchart LR
    Rob[".rob Files"] --> Parser["RobFileParser"]
    Parser --> Db["SQLite paletten.db"]
    Db --> State["GlobalState"]
    Ui["MainWindow"] --> State
    Robot["UR Robot"] --> Rpc["XML-RPC Server"]
    Rpc --> State
    Rpc --> Robot
```

## Package Position Request

```text
UR_PaketPos(index)
  -> GlobalState::packagePosition(index)
  -> optional label-invert rotation
  -> optional UR20 palette-2 coordinate transform
  -> int[9] response
```

## Concurrency Notes

- Qt event loop drives UI and network objects.
- Shared state access in `GlobalState` is protected by `QMutex`.
- Robot status monitoring uses polling/timers and dashboard sockets.
- USB database refresh is asynchronous.
- Safety monitoring uses periodic timer checks.

---
[<- Previous: XML-RPC API](XML-RPC-API) | [Home](Home) | [Next: Troubleshooting ->](Troubleshooting)
