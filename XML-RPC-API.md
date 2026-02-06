# XML-RPC API

## Endpoint

- Protocol: HTTP + XML-RPC
- Default bind: all interfaces
- Default port: `8080`

```mermaid
sequenceDiagram
    participant R as "UR Robot"
    participant X as "XmlRpcServer"
    participant G as "GlobalState"
    participant D as "DatabaseManager"

    R->>X: "HTTP XML-RPC method call"
    X->>X: "Parse method and params"
    X->>G: "Read runtime state"
    X->>D: "Read persisted plan data (if needed)"
    X-->>R: "XML-RPC response"
```

## Method Naming

Two naming styles are registered:

- `UR_*` names for robot-side compatibility
- legacy `get*` names for backward compatibility

## Core Data Methods

- `UR_SetFileName`, `UR_ReadDataFromUsbStick`
- `UR_Palette`, `UR_Karton`, `UR_Lagen`, `UR_Zwischenlagen`
- `UR_PaketPos`, `UR_AnzLagen`, `UR_AnzPakete`, `UR_PaketeZuordnung`
- `UR_Paket_hoehe`, `UR_Startlage`, `UR_Quergreifen`, `UR_CoG`
- `UR_MasseGeschaetzt`, `UR_PickOffsetX`, `UR_PickOffsetY`

## Scanner and Safety Methods

- `UR_scanner1and2niobild`, `UR_scanner1bild`, `UR_scanner2bild`, `UR_scanner1and2iobild`
- `UR_scannerStatus`
- `UR_GetKlemmungAktiv`

## UR20 Palette Control Methods

- `UR_SetActivePalette`
- `UR_RequestPaletteChange`
- `UR_GetActivePaletteNumber`
- `UR_GetPaletteStatus`
- `UR_SetZwischenLageLegen`
- `UR_GetScannerOverwrite` (alias: `UR_GetScannerOverride`)

## Legacy/Compatibility Methods

- `getPalettenDaten`, `getData`, `getPaketDaten`, `getPaketPos`
- `getLageArten`, `getAnzLagen`, `getAnzPakete`, `getLageZuordnung`
- `getZwischenlagen`, `getPaketeZuordnung`, `getStartlage`
- `getEinzelpaketLaengs`, `getKartonhoehe`, `getGewicht`
- `getKlemmungAktiv`, `getVerschiebungX`, `getVerschiebungY`
- `getLabelInvert`, `setLage`

## Introspection Helper

- `get_available_functions`: returns registered method names.

```mermaid
flowchart LR
    Core["Core Data Methods"] --> Endpoint["XML-RPC Endpoint"]
    Scanner["Scanner and Safety Methods"] --> Endpoint
    Ur20["UR20 Palette Control Methods"] --> Endpoint
    Legacy["Legacy Compatibility Methods"] --> Endpoint
```

---
[← Previous: Updates](Updates) | [Home](Home) | [Next: Architecture →](Architecture)
