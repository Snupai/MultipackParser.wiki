# Updates

The project supports signed online and offline updates.

## Release Artifacts

Each signed release should provide:

- `multipack-parser-arm64.tar.gz`
- `multipack-parser-arm64-manifest.json`
- `multipack-parser-arm64-manifest.sig`

## Online Update Flow

1. App queries GitHub latest release API.
2. Finds package + manifest + signature assets.
3. Verifies manifest signature.
4. Verifies package SHA-256.
5. Downloads/copies and installs update.

```mermaid
flowchart TD
    Check["Check Latest Release"] --> Assets["Find Package Manifest Signature"]
    Assets --> VerifySig{"Manifest Signature Valid"}
    VerifySig -- "No" --> FailSig["Stop with Verification Error"]
    VerifySig -- "Yes" --> VerifyHash{"Package SHA256 Matches"}
    VerifyHash -- "No" --> FailHash["Stop with Integrity Error"]
    VerifyHash -- "Yes" --> Install["Install Update"]
```

## Offline (USB) Update Flow

Put the same three files in:

- USB root, or
- `updates/` under USB path

The manifest `package.file` value must match the package filename.

```mermaid
flowchart TD
    Usb["USB Directory"] --> Read["Read Manifest and Signature"]
    Read --> VerifyUsbSig{"Signature Valid"}
    VerifyUsbSig -- "No" --> UsbFail["Reject USB Update"]
    VerifyUsbSig -- "Yes" --> VerifyUsbHash{"SHA256 Valid"}
    VerifyUsbHash -- "No" --> UsbFailHash["Reject Package"]
    VerifyUsbHash -- "Yes" --> Copy["Copy to Cache and Install"]
```

## Trusted Public Key

Provide trusted key by one of:

- file near app deployment
- `MULTIPACK_UPDATE_PUBLIC_KEY_FILE`
- `MULTIPACK_UPDATE_PUBLIC_KEY_PEM`

## Signing Setup (Maintainers)

Generate Ed25519 key pair:

```bash
openssl genpkey -algorithm Ed25519 -out update-signing-private.pem
openssl pkey -in update-signing-private.pem -pubout -out update-public-key.pem
```

Set GitHub secret:

- `UPDATE_SIGNING_PRIVATE_KEY_B64` = base64(private key PEM)

See repository doc `docs/UPDATE_SIGNING.md` for full release setup.

---
[← Previous: Build and Deploy](Build-and-Deploy) | [Home](Home) | [Next: XML-RPC API →](XML-RPC-API)
