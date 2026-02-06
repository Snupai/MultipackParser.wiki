# MultipackParser Wiki

MultipackParser is a Qt6/C++ application that connects Multipack pallet plans (`.rob`) with Universal Robots (UR10/UR20) palletizing workflows.

This wiki is the practical guide for operators, integrators, and developers.

## Start Here

- [Getting Started](Getting-Started)
- [Operations Guide](Operations-Guide)
- [Configuration](Configuration)
- [Command Line](Command-Line)
- [Build and Deploy](Build-and-Deploy)
- [Updates](Updates)
- [XML-RPC API](XML-RPC-API)
- [Architecture](Architecture)
- [Troubleshooting](Troubleshooting)
- [Development Notes](Development)

## What the App Does

- Imports and parses Multipack `.rob` files.
- Stores pallet plans in SQLite (`paletten.db`).
- Serves robot data via built-in XML-RPC server (default port `8080`).
- Talks to UR Dashboard Server (default port `29999`) for robot status and control.
- Monitors scanner/safety state and plays warning/alarm audio.
- Supports online and offline signed update workflows.

---
[Home](Home) | [Next: Getting Started →](Getting-Started)
