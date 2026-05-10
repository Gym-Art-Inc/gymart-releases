# Gym Art Meets — Desktop Releases

Public artifact store for [Gym Art Meets](https://gymart.org) desktop builds
(macOS, Windows, Linux). This repository holds **binaries only** — source code
is maintained privately and built by CI.

If you arrived here looking to install Gym Art Meets, head to
**[gymart.org/download](https://gymart.org/download)**.

---

## Download

The supported way to download Gym Art Meets is
**[gymart.org/download](https://gymart.org/download)**. That page is driven by
the same [`latest.json`](https://gymart.org/releases/latest.json) manifest the
desktop app uses for update checks, so you'll always land on the current
version for your operating system.

You can also browse the [Releases page](../../releases) directly if you need
a specific older version or want to inspect the artifacts before downloading.

---

## How releases work

1. A version is tagged on the source repo (`vX.Y.Z`).
2. GitHub Actions builds three artifacts in parallel on hosted runners:
   - `gym_art_meets-X.Y.Z-macos.dmg`
   - `gym_art_meets-X.Y.Z-windows.exe`
   - `gym_art_meets-X.Y.Z-linux.AppImage`
3. The artifacts are published as a GitHub Release here, alongside a
   `latest.json` manifest that pins the release version, build date, file
   sizes, and SHA-256 checksums.
4. The [Gym Art Meets website](https://gymart.org) and the desktop app both
   read `latest.json` and surface the new version automatically — the website
   updates the download links and the app prompts running users to update.

Releases are append-only. Past versions are kept indefinitely for users who
need them.

---

## Verifying a download

Every release ships with a `latest.json` containing a SHA-256 for each
artifact. To verify a downloaded file matches the published checksum:

**macOS / Linux**

```bash
shasum -a 256 gym_art_meets-X.Y.Z-macos.dmg
```

**Windows (PowerShell)**

```powershell
Get-FileHash gym_art_meets-X.Y.Z-windows.exe -Algorithm SHA256
```

Compare the output against the corresponding `platforms.<os>.sha256` field
in [`latest.json`](https://gymart.org/releases/latest.json). If they don't
match, do not run the file — re-download it, and if the mismatch persists,
contact us (see below).

---

## Code signing

Builds are not yet code-signed. Until that lands, you'll see:

- **macOS** — a Gatekeeper warning on first launch. To open the app:
  Control-click (or right-click) the application icon and choose **Open**.
  Confirm the warning dialog. macOS will remember your choice for that
  binary.
- **Windows** — a SmartScreen warning ("Windows protected your PC"). Click
  **More info**, then **Run anyway**.
- **Linux** — AppImages don't require signing. Mark the file executable
  (`chmod +x gym_art_meets-X.Y.Z-linux.AppImage`) and run it.

These warnings will go away once Apple Developer ID notarization and Windows
EV code-signing certificate provisioning are complete. Until then, the
SHA-256 checksums above are how to confirm a file is authentic.

---

## Reporting issues

This repository's issue tracker is closed — it exists only as a release
artifact store, and any issues filed here won't be triaged.

For bug reports, feature requests, and general support, please contact us
at **[gymart.org/contact](https://gymart.org/contact)**.

If you've found a security issue, please **do not** file it on a public
issue tracker. Email us via the contact form and mark the subject
"Security report".

---

## License

Gym Art Meets is proprietary software. All rights reserved.
© Gym Art. The binaries published in this repository are provided for use
with a Gym Art Meets account; redistribution, reverse engineering, or
modification is not permitted without prior written consent.
