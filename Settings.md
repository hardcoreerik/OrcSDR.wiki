# Settings

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1).

Most current Settings captures contain a private Wi-Fi name, address or receiver location, so they are held from the public wiki. The Firmware & Updates capture came from the special screenshot build and could show a different update-image status than the release. The headings below follow the current Tab5 menu.

The demo image below illustrates Wi-Fi scanning without exposing a real network. It is **not** a live settings or connectivity result.

![Demo Connectivity screen during Wi-Fi scanning](images/v0.3.0-beta.1/overlay-wifi-scanning.png)

*Demo capture from PNG-capable source `897c60a`, 29 September 2026.*

Settings is where you change device-wide preferences.

## First use

Open **Settings** from Home. For a first install, check **Firmware and Updates** for P4/C6 status before changing receiver defaults. Use [[Getting Started]] for the settings-preserving Windows installer.

## Connectivity

Use Connectivity for saved Wi-Fi networks and connection status. Keep radio reception separate from Wi-Fi troubleshooting: a Wi-Fi problem should not be mistaken for an SDR problem.

## Firmware and Updates

Check P4 host and C6 coprocessor versions here. This release expects matching ESP-Hosted **3.0.6**. Follow the on-device instructions if an update is required. The settings-safe Windows installer does not write C6 directly.

The current Firmware & Updates capture is retained in the local catalog because it came from a special screenshot build, not the published installer. Its image-availability status may differ from the release.

## Location and ADS-B

Set your receiver location here. ADS-B uses it to calculate aircraft range and bearing.

## Display and audio

Use this page for brightness, screen timeout, master volume, default sound behavior, and screen orientation.

## Radio defaults

Choose what the radio does after startup: last radio, auto-start reception, default band, and spectrum graphics.

## Data and maps

Use Data and Maps to check for optional data packs. Listening to FM does not require a data pack. Wi-Fi scans and catalog operations can pause reception.

## Storage

Storage shows SD-card health and space used by databases, maps, and recordings.

## Companion

Companion controls optional local companion and web-console features. They are optional; OrcSDR is designed to work as a standalone radio.

## System

System shows power, charge, USB, build, uptime, network, and SD status. Treat reboot, reset, export, and launcher actions carefully: they can interrupt an active listening session.

## Next: tune the experience

Start with location, volume, and display settings; then return to FM or ADS-B and confirm the change does what you expected. [Share a screenshot and the setting you changed](https://github.com/hardcoreerik/OrcSDR/issues/new) if something is confusing or especially useful.

## Development and verification

[PR #120: settings-safe installer](https://github.com/hardcoreerik/OrcSDR/pull/120) and [PR #118: M5Burner settings wording](https://github.com/hardcoreerik/OrcSDR/pull/118) support the installation guidance. The held-back captures are listed in [[Screenshot Catalog]]. The [published release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) identifies the installed package. A merged PR or source test alone does not establish live reception on every setup. Screenshots from the later capture build are identified in [[Screenshot Catalog]].
