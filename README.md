# Nifty Timer for Windows — distribution

Release artifacts for the Nifty Timer Windows client. **No source lives here.**
Source is in the `timetrack` monorepo under `apps/client-windows/`.

## Why this repo is separate

GitHub serves one `releases/latest` per repository. The macOS client reads its update
feed from `rashedulhasansojib/timetrack-app`; publishing a Windows build there would
become that repo's `latest` and every installed Mac client would go silently blind to
updates. The two platforms therefore get two repositories, and neither may be folded
into the other.

## Downloads

Get the current build from [releases/latest](../../releases/latest):

| File | Purpose |
| --- | --- |
| `NiftyTimer-windows-pilot.zip` | The application. Self-contained win-x64 — no .NET install needed. |
| `NiftyTimer-windows-pilot.zip.sha256` | Checksum sidecar. |

Both filenames are a contract. The in-app updater looks for that exact asset name and
refuses any release without a matching sidecar, so renaming either one stops every
installed client from seeing another update.

## Verifying a download

```powershell
Get-FileHash -Algorithm SHA256 .\NiftyTimer-windows-pilot.zip
```

Compare against the `.sha256` file. Pilot builds are unsigned, so SmartScreen will warn
on first run — the checksum is what tells you the download is intact.

## Installing

Extract anywhere and run `NiftyTimer.exe`. The installation guide is on the dashboard at
`/install/windows`.
