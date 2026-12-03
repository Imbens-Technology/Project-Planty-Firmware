# Planty firmware updates

This repository only holds **signed firmware releases** for Planty plant pods (ESP32-S3).
Pods check `releases/latest/download/manifest.json` and install a newer version from the
Planty app (*Device settings → Firmware update*).

Every release has two files:
- `planty-fw-<version>.bin`: the firmware.
- `manifest.json`: the version, size and an **ECDSA P-256 signature** over the firmware and its version.

A pod only installs firmware whose signature matches the public key built into it, and only
versions newer than its own. If a new version doesn't start properly, it rolls back automatically.
So a file placed here, or swapped on the way, can't take over a device.
