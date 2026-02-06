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

## Main Modules

- `core/`: app lifecycle, shared state, startup coordination
- `config/`: defaults and `settings.json` access
- `database/`: SQLite schema, load/save/filter plan data
- `system/`: `.rob` parsing, USB monitoring, update system
- `network/`: XML-RPC server and method handlers
- `robot/`: UR dashboard communication and status parsing
- `audio/`: playback queue and safety monitor
- `ui/`: Qt UI and operation workflows

## Runtime Data Flow

1. `.rob` files are parsed (`RobFileParser`).
2. Parsed data is stored in SQLite (`DatabaseManager`).
3. UI loads selected plan and updates global runtime state.
4. Robot requests values over XML-RPC.
5. Server returns pallet/package/layer/position/scanner data.

## Concurrency Notes

- Qt event loop drives UI and network objects.
- Robot status monitor runs in dedicated thread.
- USB database refresh is asynchronous (`QtConcurrent`).
- Safety monitoring uses periodic timer checks.
