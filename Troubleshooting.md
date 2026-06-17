# Troubleshooting

## App starts but no plan loads

- Confirm `.rob` files were imported into `paletten.db`.
- Verify selected plan name matches stored filename.
- Check logs in `logs/`.

## XML-RPC not reachable

- Confirm server started in UI (`ButtonDatenSenden`).
- Check `server.port` in `settings.json` (default `8080`).
- Verify firewall/network path between robot and app host.

## Robot commands fail

- Check robot IP (`robot.ip`) and dashboard port (`29999`).
- Robot must be in remote control mode for play/pause/stop.

## USB import/update not working

- Confirm `server.usb_path` points to mounted USB path.
- Ensure `.rob` files are valid and readable.
- For offline updates, verify manifest/signature/package names.

## Update verification fails

- Confirm the app was built with OpenSSL support; signed update verification requires it.
- If using a public-key override, confirm it matches the private key used to sign the release.
- Check signature file and manifest belong to same release.
- Confirm package SHA-256 matches manifest.

## No audio alerts

- Check volume toggle in UI.
- Verify custom audio file paths in settings.
- Ensure audio backend is available on target OS.

---
[← Previous: Architecture](Architecture) | [Home](Home) | [Next: Development Notes →](Development)
