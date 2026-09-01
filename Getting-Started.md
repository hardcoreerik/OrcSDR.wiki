# Getting Started: hear your first station

## What you need

- M5Stack Tab5
- RTL-SDR Blog V4
- USB connection from the Tab5 USB Host port to the SDR
- A suitable antenna for what you want to receive
- A Windows PC with ESP-IDF 5.5.4 to build and flash the Tab5

## Install and flash

1. Install ESP-IDF 5.5.4 and clone [OrcSDR](https://github.com/hardcoreerik/OrcSDR). Keep the RTL-SDR disconnected while flashing.
2. Follow the repository’s [Tab5 ESP-Hosted 3.0.6 migration guide](https://github.com/hardcoreerik/OrcSDR/blob/main/docs/user-guide/tab5-esp-hosted-3-migration.md). It is the current source for the matching C6 firmware, native build, and app-only flash command.
3. Connect the RTL-SDR Blog V4 and antenna to the Tab5 USB Host port after the P4 application is installed.

The Tab5 C6 must use matching ESP-Hosted **3.0.6** firmware. A normal P4 application flash does not update it. PlatformIO and the Arduino IDE are not supported OrcSDR build or flash paths. The older `install-orcsdr.ps1` script is for historical 2.12.6 releases, not the current 3.0.6 acceptance path.

## First listen

1. Power on the Tab5 and wait for **Ready**.
2. Tap **OrcSDR** to arrive at Home.
3. Open [[FM Radio]].
4. Use **Seek +** or **Seek −** to find a station, or enter a frequency you know.
5. Raise the header volume. When you can hear the station and see a peak on the spectrum, OrcSDR is working.

## A good first test

Use [[FM Radio]] first. A local FM broadcast station is the quickest way to confirm the screen, SDR, audio, tuning, and spectrum all work together.

## A note about antennas and power

The nearest antenna is rarely ideal for every band. Use an FM antenna for FM, a 1090 MHz antenna for ADS-B, and an antenna matched to your local LoRa band for LoRa. Better placement and antenna choice usually matter more than changing settings.

Use a stable power source. After flashing, unplug the PC USB Serial/JTAG cable before regular use; leaving it attached can cause a brownout under Wi-Fi and RTL load.
