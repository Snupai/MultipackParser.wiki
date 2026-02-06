# Configuration

Configuration is stored in `settings.json` in the working directory.

## Minimal Example

```json
{
  "info": { "version": "1.7.9", "UR_Model": "UR10" },
  "robot": { "ip": "192.168.0.1", "dashboard_port": 29999 },
  "server": { "port": 8080, "usb_path": "/media/usb0" },
  "database": { "path": "paletten.db" },
  "audio": { "enabled": true, "volume": 0.8 }
}
```

## Important Keys

- `info.UR_Model`: `UR10` or `UR20`
- `robot.ip`: robot controller IP
- `robot.dashboard_port`: UR dashboard port (default `29999`)
- `server.port`: XML-RPC port (default `8080`)
- `server.usb_path`: USB directory scanned for `.rob` and offline updates
- `database.path`: SQLite file path
- `audio.enabled`, `audio.volume`: audio behavior
- `admin.alarm_sound_file`, `admin.scanner_warning_sound_file`: custom alert files
- `admin.password_hash`: salted hash format `salt_hex$hash_hex`
- `admin.usb_key`, `admin.usb_expected_value`: settings bypass key file

## Security Notes

- Default admin password is initialized to `666666` hash if missing.
- Change admin password on first deployment.
- Protect `settings.json` and update signing keys.

## Update Signing Runtime Keys

The updater can read trusted public key from:

- `MULTIPACK_UPDATE_PUBLIC_KEY_PEM` (inline PEM)
- `MULTIPACK_UPDATE_PUBLIC_KEY_FILE` (path to PEM)

If unset, the app expects a deployed public key file near the executable.

---
[← Previous: Operations Guide](Operations-Guide) | [Home](Home) | [Next: Command Line →](Command-Line)
