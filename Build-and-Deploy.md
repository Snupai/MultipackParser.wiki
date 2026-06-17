# Build and Deploy

The C++ rewrite is a Qt6/C++17 CMake project. The main executable target is `multipack-parser`; shared application code is built as `multipack-lib`.

## Requirements

| Dependency | Notes |
|---|---|
| CMake 3.20+ | Required by the top-level project. |
| C++17 compiler | GCC, Clang, MSVC, or MinGW with C++17 support. |
| Qt6 | Required components: Core, Widgets, Network, Sql, Multimedia, Concurrent, UiTools. Qt Test is required only with `BUILD_TESTS=ON`. |
| Threads | Required. |
| SQLite3 | Optional CMake package; the application also uses Qt SQL. |
| OpenSSL | Optional at configure time, but required for signed update verification. |
| VTK | Optional visualization support when `ENABLE_VTK=ON`. |

## Native Build Scripts

Linux/macOS:

```bash
./build.sh
./build.sh --debug
./build.sh --clean --run
./build.sh --portable
./build.sh --jobs 8
```

Windows:

```powershell
.\build.bat
.\build.bat --debug
.\build.bat --clean --run
.\build.bat --arm64
```

## Manual CMake Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target multipack-parser -j
./build/bin/multipack-parser
```

## CMake Options

| Option | Default | Meaning |
|---|---:|---|
| `BUILD_TESTS` | `OFF` | Build Qt test executables from `tests/`. |
| `ENABLE_VTK` | `ON` | Enable VTK-backed visualization when VTK is found. |
| `STATIC_BUILD` | `OFF` | Reserved build switch for static packaging. |
| `MULTIPACK_SAFE_ARM64_EMULATION` | `OFF` | Disable aggressive ARM CPU tuning for more stable Docker/QEMU ARM64 builds. |

## Running Tests

```bash
cmake -S . -B build-tests -DBUILD_TESTS=ON -DENABLE_VTK=OFF
cmake --build build-tests
ctest --test-dir build-tests --output-on-failure
```

On Windows, the Qt6 `bin` directory must be on `PATH` before running tests or the executable directly.

## ARM64 Deployment Bundle

Linux/macOS host:

```bash
./docker-build.sh
```

Windows host:

```powershell
.\docker-build.bat
.\docker-build.bat --portable
```

Expected output:

```text
output/multipack-parser-arm64.tar.gz
output/multipack-parser-arm64-portable.run
```

The portable `.run` file is a single-file Linux launcher. The app contains the
default update public key in the binary, so these ARM64 deliverables do not need
a separately provisioned `update-public-key.pem` for normal signed updates.

Tag release workflow assets also include:

```text
multipack-parser-arm64-manifest.json
multipack-parser-arm64-manifest.sig
```

---
[<- Previous: Command Line](Command-Line) | [Home](Home) | [Next: Updates ->](Updates)
