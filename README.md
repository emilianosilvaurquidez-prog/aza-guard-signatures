# Aza Guard rule updates

This repository only hosts releases of the detection rules of
[Aza Guard](https://azasec.com), an antivirus for Linux by AzaSec.

Each release holds three files:

- `aza-signatures-N.tar.gz`: the YARA rules of version N.
- `manifest.json`: the version, size and SHA-256 of that archive.
- `manifest.json.sig`: the ed25519 signature of the manifest.

Aza Guard checks for a new release every 6 hours. It installs one only if the
signature matches the public key built into Aza Guard and the archive matches
the manifest; otherwise it keeps the rules it has.

To update by hand: `sudo aza signatures update --source aza-guard`
