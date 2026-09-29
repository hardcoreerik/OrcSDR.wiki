# LoRa Monitor

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Device screenshots below came from a PNG-capable build based on later `main` source; see [[Screenshot Catalog]].

The LoRa dashboard is an experimental receive and analysis surface.

- **Overview** shows a LoRa-focused 500 kHz spectrum, the selected 250 kHz channel
  edges, a stable noise-relative waterfall, signal strength in dBFS, capture
  controls, and recent traffic. **Scan Band** briefly surveys up to 14
  evenly spaced channel centers, shows its three strongest readings, and restores
  the selected channel. These readings are not calibrated dBm or packet detections.
- **Nodes** lists received sender records; missing fields remain unknown.
- **Traffic** retains bounded receive events and packet details. Message rows show
  the fixed UTC receipt timestamp and repaint only when content changes. Packet
  Details adds monotonic age and updates it once per second. **TIME NOT SET** is
  shown when UTC was unavailable. The
  event list uses the full panel width for readable timestamps and messages.
  Its upper toolbar switches between messages and retained packet details,
  saves the recent log, changes the filter, or clears the in-memory events.
- **Map** plots positions only when a packet contains usable coordinates.
- **RF Health** reports receiver rate, drops, capture/log state, and decoder readiness.

LoRa packet capture and Meshtastic interpretation depend on the selected spreading factor, bandwidth, channel, and keys. OrcSDR does not transmit from these pages.


The five current views appear below. They were empty of verified traffic during this capture, which is not a decoder failure by itself.

## First use

Fit an antenna for the local LoRa band, select the region and channel parameters, then start monitoring on Overview. Check Traffic for received packets; an empty Nodes or Map view is normal until usable data arrives.

## Screens on the Tab5

These are actual 1280 × 720 Tab5 captures from 29 September 2026, using PNG-capable source `897c60a`. They show the interface, not proof of reception. **Live** and **demo** refer to capture mode; the source is newer than the published release binary. See [[Screenshot Catalog]] for file hashes and provenance.

### Overview (live)

![Overview view on Tab5, live capture](images/v0.3.0-beta.1/lora-overview.png)

### Nodes (live)

![Nodes view on Tab5, live capture](images/v0.3.0-beta.1/lora-nodes.png)

### Traffic (live)

![Traffic view on Tab5, live capture](images/v0.3.0-beta.1/lora-traffic.png)

### Map (live)

![Map view on Tab5, live capture](images/v0.3.0-beta.1/lora-map.png)

### Rf Health (live)

![Rf Health view on Tab5, live capture](images/v0.3.0-beta.1/lora-rf-health.png)

## Development and verification

[PR #18: native Meshtastic decoder](https://github.com/hardcoreerik/OrcSDR/pull/18) and [PR #91: decoder validation](https://github.com/hardcoreerik/OrcSDR/pull/91) record the implementation and refinement. The [published release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) identifies the installed package. A merged PR or source test alone does not establish live reception on every setup. Screenshots from the later capture build are identified in [[Screenshot Catalog]].
