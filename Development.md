# Development Notes

## Repository Layout

- `include/multipack/`: public headers
- `src/`: implementation by domain (`core`, `ui`, `network`, `robot`, etc.)
- `ui/`: Qt Designer forms/resources
- `resources/`: icons/audio assets
- `docs/`: deeper technical docs

## Build for Development

```bash
./build.sh --debug
```

## Useful Docs in Repo

- `docs/BUILDING.md`
- `docs/architecture.md`
- `docs/MIGRATION.md`
- `docs/UPDATE_SIGNING.md`

## Database Notes

- SQLite file defaults to `paletten.db`.
- Main plan metadata table: `paletten_metadata`.
- Related tables include dimensions, layer mappings, and package positions.

## Coding Notes

- C++17 + Qt6 signals/slots.
- Ownership mostly via QObject parenting and smart pointers.
- Runtime state shared through `GlobalState`.

---
[← Previous: Troubleshooting](Troubleshooting) | [Home](Home) | [Next: Home →](Home)
