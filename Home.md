# OrcSDR: radio freedom, without the laptop

OrcSDR turns an **M5Stack Tab5** and an **RTL-SDR Blog V4** into a handheld radio. Plug in the receiver, connect an antenna, and use the touch dashboards to tune FM, watch aircraft, monitor LoRa traffic, and explore the air around you—without carrying a laptop.

![OrcSDR Home screen](images/home.png)

## Your first radio moment

1. Set up the Tab5 by following [[Getting Started]].
2. Connect the RTL-SDR Blog V4 and a suitable antenna to the Tab5 USB Host port.
3. From the boot screen, wait for **Ready**, then tap **OrcSDR**.
4. Open [[FM Radio]], tune a familiar local station, and turn up the volume.

You have your first win when you can hear the station and see its signal on the spectrum. Home is the safe place to return to: it remembers recent dashboards and keeps the live spectrum, waterfall, frequency, and volume close by.

## What you can try today

- **[[FM Radio]]** — **Implemented.** Listen, tune, and read station text.
- **[[ADS-B Aircraft]]** — **Experimental.** Watch 1090 MHz aircraft traffic; live results depend on your antenna and location.
- **[[LoRa Monitor]]** — **Experimental.** Receive-only monitoring of compatible LoRa and Meshtastic traffic.
- **[[P25 Preview]]** — **Work in progress.** Phase I clear voice is verified; encrypted calls are detected and muted while wider system compatibility is developed.
- **[[Settings]]** — **Implemented.** Device settings, with optional connectivity features still evolving.
- **[[RF Lab]]** — **Implemented test bench.** Inspect the live receiver path and save short measurement sessions to SD.
- **[[RTL-SDR Driver]]** — The supported Blog V4 USB path and its current integration boundary.

## What is taking shape

OrcSDR is continuing to harden the standalone radio while exploring **limited Wi-Fi analysis at 2.4 GHz**. We are also investigating Wi-Fi CSI with additional ESP32 nodes to learn what is practical for mesh experiments.

This is early exploration, not a current downloadable receiver feature. The [repository feature-status guide](https://github.com/hardcoreerik/OrcSDR/blob/main/docs/user-guide/feature-status.md) remains the detailed source for what is implemented, experimental, deferred, or unavailable.

## Help shape OrcSDR

If something works beautifully—or does not—[share what you found](https://github.com/hardcoreerik/OrcSDR/issues/new). Include your Tab5 and SDR, antenna and band, what you expected, and what happened. Real-world reports help set the next priorities.
