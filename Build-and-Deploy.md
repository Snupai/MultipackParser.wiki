# Build and Deploy

## Native Build Script

Recommended local build:

```bash
./build.sh
```

Useful options:

- `--debug` build debug configuration
- `--clean` remove build dir first
- `--run` run after successful build
- `--jobs N` set parallel jobs

Example:

```bash
./build.sh --clean --debug --run
```

## Manual CMake Build

```bash
mkdir -p build
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target multipack-parser -j
```

## CMake Options

- `ENABLE_VTK` (default `ON`)
- `BUILD_TESTS` (default `OFF`)
- `STATIC_BUILD` (default `OFF`)

## ARM64 Deployment Bundle (Docker)

```bash
./docker-build.sh
```

Creates:

- `output/multipack-parser-arm64.tar.gz`
- `output/multipack-parser-arm64/` (expanded bundle)

Run on target machine:

```bash
cd /opt/multipack-parser
./run.sh
```

Optional systemd service file is included as `multipack-parser.service` inside the bundle.

## Cross-Compile Script

Alternative (requires cross toolchain):

```bash
./scripts/build_arm64.sh
```

---
[← Previous: Command Line](Command-Line) | [Home](Home) | [Next: Updates →](Updates)
