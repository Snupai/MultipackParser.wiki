# Command Line

The built executable is named `multipack-parser`.

```text
Usage: multipack-parser [options]

Options:
  -h, --help                  Show command help and exit
  -V, --version               Print version information and exit
  --license                   Print license information and exit
  -v, --verbose               Enable verbose/debug logging
  --no-virtual-keyboard       Disable the built-in on-screen keyboard
```

## Examples

```bash
./multipack-parser
./multipack-parser --version
./multipack-parser --verbose
./multipack-parser --no-virtual-keyboard
./multipack-parser --license
```

On Windows development builds:

```powershell
.\build\bin\multipack-parser.exe --verbose
```

## Runtime Environment

On Linux, `main.cpp` sets Raspberry Pi friendly defaults when variables are not already set.

| Variable | Default behavior |
|---|---|
| `QT_X11_NO_MITSHM` | Set to `1`. |
| `LIBGL_ALWAYS_SOFTWARE` | Set to `1`. |
| `QT_OPENGL` | Set to `software`. |
| `QT_QUICK_BACKEND` | Set to `software`. |
| `QSG_RHI_BACKEND` | Set to `software`. |
| `QT_XCB_GL_INTEGRATION` | Set to `none`. |
| `QT_QPA_PLATFORM` | Set to `xcb`. |
| `LANG` | Set to `de_DE.UTF-8` when inherited locale is `C`, `C.UTF-8`, or `POSIX`. |
| `MULTIPACK_VERBOSE` | Set to `1` by `--verbose`, otherwise `0`. |
| `MULTIPACK_VIRTUAL_KEYBOARD` | Set to `0` only when `--no-virtual-keyboard` is supplied. |

Fullscreen behavior is controlled by `MULTIPACK_FULLSCREEN`.

| Value | Behavior |
|---|---|
| unset or `1` | Frameless maximized kiosk window. |
| `0` | Normal windowed mode. |

---
[<- Previous: Configuration](Configuration) | [Home](Home) | [Next: Build and Deploy ->](Build-and-Deploy)
