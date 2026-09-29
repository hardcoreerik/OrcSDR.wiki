# CB Radio

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Device screenshots below came from a PNG-capable build based on later `main` source; see [[Screenshot Catalog]].

Open **CB RADIO** for the 40-channel receiver. OrcSDR receives only.

## First use

Attach an antenna suitable for 27 MHz. Open **CB RADIO → Listen**, choose a channel and mode, then set a comfortable volume. To scan, press **SCAN** and watch for a stop; use **Hold** to remain there or **Skip** to move on. A scan stop is only a signal candidate—listen before identifying a transmission.

## Controls and views

- **Listen:** choose a channel and AM, USB or LSB; adjust clarifier and squelch.
- **Spectrum:** view activity across the 40-channel band.
- **Activity:** inspect recent activity and scan stops.
- **Channels:** inspect channels and manage lockouts.
- **Setup:** adjust scanner threshold, hang time, maximum hold, priority and related options.

Start a scan to search for activity. **Hold** retains the current channel; **Skip** leaves the current stop. Lockouts exclude channels from scanning. A carrier or scan stop is not proof of useful voice audio.

This release tunes CB directly on V4/V4L rather than through the HF upconverter, addressing an observed broadcast-AM image on CB. This does not remove all possible interference.

The earlier channel panel has runtime evidence. The newer band-wide scanner has host regression coverage; full Tab5 hardware and RF acceptance remain open. Relative S readings are not calibrated field strength. If scanning finds nothing, verify the antenna, channel and squelch before changing scanner thresholds; see [[Troubleshooting]].

The first five images below are the dedicated CB dashboard. The later Radio, Scope and Capture screens show shared receiver views.

## Screens on the Tab5

These are actual 1280 × 720 Tab5 captures from 29 September 2026, using PNG-capable source `897c60a`. They show the interface, not proof of reception. **Live** and **demo** refer to capture mode; the source is newer than the published release binary. See [[Screenshot Catalog]] for file hashes and provenance.

### Listen (live)

![Listen view on Tab5, live capture](images/v0.3.0-beta.1/cb-listen.png)

### Spectrum (live)

![Spectrum view on Tab5, live capture](images/v0.3.0-beta.1/cb-spectrum.png)

### Activity (live)

![Activity view on Tab5, live capture](images/v0.3.0-beta.1/cb-activity.png)

### Channels (live)

![Channels view on Tab5, live capture](images/v0.3.0-beta.1/cb-channels.png)

### Setup (live)

![Setup view on Tab5, live capture](images/v0.3.0-beta.1/cb-setup.png)

### Radio (live)

![Radio view on Tab5, live capture](images/v0.3.0-beta.1/cb-radio.png)

### Scope (live)

![Scope view on Tab5, live capture](images/v0.3.0-beta.1/cb-scope.png)

### Capture (live)

![Capture view on Tab5, live capture](images/v0.3.0-beta.1/cb-capture.png)

## Development and verification

- [PR #105: band-wide CB scanner](https://github.com/hardcoreerik/OrcSDR/pull/105) records the scanner implementation and host tests. Its [merge commit](https://github.com/hardcoreerik/OrcSDR/commit/0e3c2b800113647a0472944de3b9840f8f4118d0) is a permanent source reference.
- [PR #113: CB direct route and gain controls](https://github.com/hardcoreerik/OrcSDR/pull/113) records the later routing change. Its [merge commit](https://github.com/hardcoreerik/OrcSDR/commit/fe41efaec1d5e142538832b5ca6e0e05d7be081f) is a permanent source reference.
- [Beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) identifies the installed package. The PRs and source tests do not establish full Tab5 or RF acceptance. [[Screenshot Catalog]] identifies the separate build used for these images.
