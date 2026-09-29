# ADS-B Aircraft

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Device screenshots below came from a PNG-capable build based on later `main` source; see [[Screenshot Catalog]].

ADS-B receives live broadcasts on **1090 MHz**. Use a 1090 MHz antenna and set receiver location in [[Settings]] for range and bearing.

| Page | What to look for |
| --- | --- |
| **Radar** | Aircraft with decoded positions; select a target for details |
| **List** | Aircraft, including those without a usable position |
| **Target** | Available callsign, altitude, speed, heading and position |
| **Stats** | CRC-valid messages, aircraft count, receiver activity and drops |

Location and radar range are global **Settings → Location and ADS-B** options, not a fifth ADS-B tab. Optional databases add metadata; unknown fields remain unknown.

**The current dashboard is live-only.** The captures below show no aircraft at the time of capture; they do not imply that ADS-B reception was tested or failed. The Radar image is held locally because it shows the receiver's precise coordinates. An empty radar can coexist with received messages when positions have not yet been decoded.

If empty, inspect Stats, check antenna and placement, and allow time for local traffic. Signal level alone does not establish decoding.

## Screens on the Tab5

These are actual 1280 × 720 Tab5 captures from 29 September 2026, using PNG-capable source `897c60a`. They show the interface, not proof of reception. **Live** and **demo** refer to capture mode; the source is newer than the published release binary. See [[Screenshot Catalog]] for file hashes and provenance.

### List (live)

![List view on Tab5, live capture](images/v0.3.0-beta.1/adsb-list.png)

### Target (live)

![Target view on Tab5, live capture](images/v0.3.0-beta.1/adsb-target.png)

### Stats (live)

![Stats view on Tab5, live capture](images/v0.3.0-beta.1/adsb-stats.png)
