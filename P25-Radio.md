# P25 Radio

> **Update:** P25 now lives inside the [[Digital Voice]] dashboard (scanning, trunk following, names, setup). The standalone P25 screen described below was removed on `main` in [PR #271](https://github.com/hardcoreerik/OrcSDR/pull/271); this page describes the published v0.3.0-beta.1 behavior and the profile file format, which is still supported.

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Device screenshots below came from a PNG-capable build based on later `main` source; see [[Screenshot Catalog]].

**Phase I clear voice is verified on tested systems. Wider compatibility remains work in progress. Phase II voice audio is not implemented.**

## First use

Choose or import a local system in **Systems**, return to Monitor, then use **SURVEY** to find control-channel candidates. Wait for sync before expecting talkgroup activity. Only clear Phase I voice is supported for listening; Phase II voice audio is unavailable.

## Start monitoring

1. Open **Systems** and select or import a local profile. A clean installation assumes no particular city or system.
2. Tap **SURVEY** for control-channel candidates. **STOP SURVEY** returns to the selected control channel.
3. Wait for synchronization and system identity.
4. Leave **AUTO FOLLOW** enabled for eligible clear voice grants.
5. Use **HOLD** for the displayed talkgroup. **HOLD NEXT** binds to the next eligible talkgroup if none is displayed. **SKIP** leaves the current call temporarily.

## Pages

- **Monitor:** control/voice state, current call, survey, hold and skip.
- **Spectrum:** energy around the active channel.
- **Talkgroups:** recent decoded activity; unknown IDs stay unlabeled.
- **Systems:** select, import, export, rename or delete profiles. Deletion requires confirmation.
- **RF Health:** synchronization, demodulator, decode quality and receiver health.

Profiles live at `/orcsdr/p25/<profile-id>/profile.cfg`. Import reads `/orcsdr/p25-import.cfg`; export writes `/orcsdr/exports/p25-profile.cfg`. Up to 16 profiles are supported.

Encrypted audio is muted. **SKIP ENCRYPTED** returns to the control channel; OrcSDR does not decrypt traffic. Phase II grant/synchronization work is not voice support. Simulcast and multipath results depend on site and setup.

The screenshots below show the current page layout on the capture device. They do not establish reception on other systems or antennas.

## Screens on the Tab5

These are actual 1280 × 720 Tab5 captures from 29 September 2026, using PNG-capable source `897c60a`. They show the interface, not proof of reception. **Live** and **demo** refer to capture mode; the source is newer than the published release binary. See [[Screenshot Catalog]] for file hashes and provenance.

### Monitor (live)

![Monitor view on Tab5, live capture](images/v0.3.0-beta.1/p25-monitor.png)

### Spectrum (live)

![Spectrum view on Tab5, live capture](images/v0.3.0-beta.1/p25-spectrum.png)

### Talkgroups (live)

![Talkgroups view on Tab5, live capture](images/v0.3.0-beta.1/p25-talkgroups.png)

### Systems (live)

![Systems view on Tab5, live capture](images/v0.3.0-beta.1/p25-program.png)

### Rf Health (live)

![Rf Health view on Tab5, live capture](images/v0.3.0-beta.1/p25-rf-health.png)

## Development and verification

[PR #8: P25 dashboard and Phase I receiver](https://github.com/hardcoreerik/OrcSDR/pull/8), [PR #52: encrypted voice handling](https://github.com/hardcoreerik/OrcSDR/pull/52), and [PR #57: Phase II foundation](https://github.com/hardcoreerik/OrcSDR/pull/57) distinguish implemented monitoring from unavailable Phase II audio. The [published release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) identifies the installed package. A merged PR or source test alone does not establish live reception on every setup. Screenshots from the later capture build are identified in [[Screenshot Catalog]].
