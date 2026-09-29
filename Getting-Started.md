# Getting Started

This guide covers the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) for the M5Stack Tab5.

## What you need

- M5Stack Tab5, stable power and a supported RTL-SDR.
- USB connection to the Tab5 **USB Host** port.
- A suitable antenna; start with broadcast FM.
- A microSD card for profiles, databases and recordings. Basic FM listening does not require one.

## Install without losing saved settings (Windows)

1. Download `OrcSDR-Tab5-v0.3.0-beta.1-installer-windows-amd64.zip` from the [release page](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) and extract the whole ZIP.
2. Connect the powered-on Tab5 to your PC with a USB-C data cable.
3. Run `install.bat` from the extracted folder. If several Espressif devices are connected, choose the Tab5's port.
4. Wait for **DONE** and the automatic restart. The installer verifies the files and chip, then writes the program without erasing the settings area or the C6 radio.

**M5Burner resets saved settings on this release**, even when its erase option is off. If you use M5Burner, record your Wi-Fi details, location and display preferences first. See the release page for its installation instructions.

After installation, open **Settings → Firmware & Updates**. The P4 host and C6 coprocessor should both report ESP-Hosted **3.0.6**. Follow the on-device update instructions if they do not match; the Windows installer does not write C6 directly.

For source builds, follow the native ESP-IDF [migration guide](https://github.com/hardcoreerik/OrcSDR/blob/1d1bf64bce9d874b1b58ae9690ea9c6540b69ab6/docs/user-guide/tab5-esp-hosted-3-migration.md). PlatformIO and Arduino IDE are not supported build paths.

## First listen

1. Attach receiver and antenna.
2. Let startup checks finish and acknowledge **OK**. Missing SD, network or receiver should still reach the button after checks time out.
3. Open **FM RADIO** from Home.
4. Enter a familiar frequency or use seek.
5. Unmute and raise header volume. Try SMART gain initially when available.

The release starts reception when a supported receiver is attached after startup. A dashboard opening does not prove the receiver can tune its band.

See [[Gain and Shared Controls]], [[RTL-SDR Driver]] and [[Troubleshooting]].

## What success looks like

You can reach Home, open FM, hear a known local station and see activity on its spectrum. This checks a basic listening path with your receiver and antenna; it does not validate every dashboard or band. If any step fails, use [[Troubleshooting]] and record the exact screen and receiver.

## Development and verification

The [beta.1 release page](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) is the source for the installer package. [PR #120](https://github.com/hardcoreerik/OrcSDR/pull/120) records its settings-preserving design, while [PR #118](https://github.com/hardcoreerik/OrcSDR/pull/118) records the M5Burner settings warning. Neither PR substitutes for checking the installed P4 and C6 versions on your device.
