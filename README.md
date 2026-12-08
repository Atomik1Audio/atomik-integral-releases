# Atomik Integral - releases

Installers and the update feed for Atomik Integral. Source code lives elsewhere (private).

- `latest.json` - read by every installed copy at start-up. When its version is newer,
  the app shows an "Update available" toast; Update downloads the Setup below,
  checks its SHA-256 and installs it over the old version.
- `AtomikIntegral-Setup-vX.Y.Z.exe` - the installer for that version.
