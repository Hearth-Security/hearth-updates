# Hearth Security updates

Served at https://updates.hearthsecurity.net/ (GitHub Pages).

- `desktop/latest.json` + `latest.json.sig`: the newest Hearth Desktop release, signed.
  Hearth Desktop only installs an installer whose SHA-256 matches this signed file.
- Installers are attached to this repo's Releases (`desktop-X.Y.Z`), not committed.

Made with `labtool release-desktop` in the (private) source repo. Never commit keys here.
