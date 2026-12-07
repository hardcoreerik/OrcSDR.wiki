# POCSAG and FLEX Pager Monitor

The pager monitor receives **POCSAG** (512, 1200 and 2400 bit/s) and **FLEX** (1600, 3200 and 6400 bit/s) paging on the M5Stack Tab5 with an RTL-SDR. It is receive-only.

> **Privacy and law.** Paging channels often carry other people's personal and medical information. In many places it is illegal to read, store or share traffic that is not addressed to you. Check the rules where you are, and do not publish what you receive. No third-party capcodes or message text appear on this page.

**Source level:** `main` (merged in [PR #289](https://github.com/hardcoreerik/OrcSDR/pull/289) and [PR #290](https://github.com/hardcoreerik/OrcSDR/pull/290)), with esp-rtl-sdr v0.99. This is newer than the last published release binary until a new release is cut.

## Quick start

1. Plug in the RTL-SDR and an antenna that suits the band (VHF about 150 MHz, UHF about 454 to 465 MHz, or 929/931 MHz).
2. Open **POCSAG** from Home.
3. Tune a channel with **KEYPAD**, or tap **DISCOVER** to search the channels listed for your area.
4. Watch **SIGNAL** first: it shows whether anything is being demodulated before a page appears on **LIVE**.

## Receiver modes

The pill at the left of the receiver bar always says which mode is running.

| Pill | What the radio is doing | Use it when |
|---|---|---|
| `SINGLE` | Stays on one frequency. | You know the busy channel and want every page on it. |
| `WATCH n` | Cycles your monitoring list (up to 8 channels). Each quiet channel is probed for about 0.15 s; a carrier or a sync lock holds it for 6 s, extended while pages keep decoding. | You follow a few known channels. One to four is quickest; more than four makes each cycle slower. |
| `SCAN` | Walks a list of candidate channels (the **DISCOVER** button, or **SCAN ALL** on CHANNELS). | You do not yet know what is active near you. |
| `HOLD` | A scan or watch has stopped on activity and will move on when it goes quiet. | Shown automatically. |
| `BURST 2.3M` / `BURST 3.1M` | Does not hop channel by channel. It captures a wide block (2.304 or 3.072 MS/s), watches up to 64 channels plus unlisted peaks, and decodes inside the block without retuning. | Short, sparse pages across a crowded band such as 929/931 MHz, where hopping would miss most of them. |

Notes on BURST:

- Usable width is about 1.9 MHz at 2.304 MS/s and 2.8 MHz at 3.072 MS/s. A wider list is split into several blocks, which are visited in turn.
- Channels are kept clear of the tuner's centre (DC) spike.
- The block is held while a multi-part FLEX message is still arriving.
- 3.072 MS/s is an option, not the default. Select it with `RTL_POCSAG_BURST_RATE 3072K`.

Scan dwell on **CHANNELS** cycles **FAST 6 s**, **PAT 30 s**, **DEEP 5 min** and **EXT 30 min**. Long dwells matter because many paging transmitters are silent for minutes. **MULTI** repeats passes so that quiet channels get more than one chance.

## The five tabs

### LIVE

The newest page, the earlier feed, the monitoring list (8 channel chips) and the scan controls. Tap the newest page (or **MESSAGE DETAILS**) for a full reader that does not stop reception.

### PAGES

Up to 96 decoded pages held in RAM.

- Filters: **ALL, PLAIN, OPAQ, FLEX, POC, NUM**.
- **AUTO ON/OFF** switches the SD auto-log.
- **SAVE SD** exports the list to `/orcsdr/pocsag_pages.csv`.
- **CLEAR** needs two taps and wipes RAM only. Files on the card are not touched.
- A selected page stays selected while new ones arrive, and its frequency is shown.

The inspector shows the same page five ways:

| View | Shows |
|---|---|
| `TEXT` | The decoded text. |
| `HEX` | The payload bytes. |
| `BITS` | The payload bits. |
| `HDR` | Protocol header fields; for FLEX binary, the header flags, checksums and fragment pairing. |
| `APP` | The application-layer reading: what kind of data this appears to be, and why. |

Decoding profiles include `AUTO`, `RAW`, `ASCII-7`, `LATIN-1`, `WIN-1252` and `UTF-16LE`. Changing the profile changes only how the bytes are read; the received bytes are kept as they arrived.

### CHANNELS

The channel browser and monitoring-list editor.

- Seven scopes: **LOCAL DB, WATCHLIST, 152/158 VHF, 454/462 UHF, 931 MHz, 929 MHz, INTL/HAM**.
- Filters: **ALL, VERIFIED, ACTIVE, HIDDEN**, plus **FCC PAGING ONLY / ALL**, and **SORT**.
- Tap **+** at the left of a row to watch that channel.
- Tap a row to **Tune**, add to the **Watchlist**, **Rename**, add **Notes** or **Hide** it.

**Local database.** A compact US FCC licence database is built into the firmware's data set. After you choose your area in Settings, nearby licensed paging transmitters (within 80 km) label channels and seed the list. A licence record says that someone may transmit there. It does not say that they are transmitting, or that the signal is paging you can decode.

**Verified.** A channel is marked verified only after paging data with valid error correction has been received on it.

### CAPCODES

Pager IDs seen on air, tied to the frequency they were heard on (**THIS FREQ / ALL FREQS**), with hit counts and the latest message of the session. For each ID: **ALIAS**, **GROUP**, **WATCH**, **MUTE** (hides it from LIVE) and **VIEW PAGES**.

### SIGNAL

The demodulator's own view: 2-FSK soft decisions, the codeword error-correction strip, the symbol lattice, and baud and polarity controls. With no lock, the plots show live noise, dimmed and tagged `NOISE`, so a stalled receiver is easy to tell from a quiet channel. Tapping **CODEWORDS (TAP)** opens the activity view.

## What the page labels mean

OrcSDR does not guess that unreadable text is encrypted. It labels what it can actually tell.

| Label | Meaning |
|---|---|
| `FEC CORRECTED` | Bit errors were repaired. Usually right, but check important content. |
| `FORMAT GUESSED` | The numeric/alphanumeric type was inferred. |
| `FORMAT UNKNOWN`, `HEX / BINARY` | Not text. Raw data is preserved. |
| `APP DATA` and opaque / Base64 labels | Structured or encoded data with no known reading. |
| `SECURE VEC` | The FLEX header marks it as a secure message. |
| `ENCRYPTED`, `NO KEY` | A documented encrypted format; you have not supplied a matching key. |
| `CAND DEC`, `APP VALID`, `AUTH DEC`, `DEC FAIL` | Results of decrypting with **your own** key, from weakest to strongest evidence, or failure. |

**Owner keys.** If you operate your own AES-encrypted pagers, put the keys in `/orcsdr/pocsag_keys.cfg`. This is for traffic you are authorised to read.

## Files on the SD card

| File | Contents |
|---|---|
| `/orcsdr/pocsag/autolog_YYYYMMDD.csv` | Auto-log, one file per UTC day (`autolog_boot.csv` while the clock is unset). |
| `/orcsdr/pocsag_pages.csv` | Manual export from PAGES. |
| `/orcsdr/pocsag_channels.csv` | Channel names, notes, badges and hidden flags. |
| `/orcsdr/pocsag_capcodes.csv` | Aliases, groups, watch and mute. |
| `/orcsdr/pocsag_watchlist.cfg` | The monitoring list. |
| `/orcsdr/pocsag_scan.cfg` | Your own scan list: one frequency in Hz per line, `dwell_ms=` optional. |
| `/orcsdr/pocsag_verified.csv` | Channels verified by reception. |
| `/orcsdr/pocsag_keys.cfg` | Your own decryption keys. |
| `/orcsdr/db/us_fcc.ordb.z` | The area database. |

Auto-log behaviour: rows are buffered in PSRAM and written in small pieces from the main loop, on every screen. A row leaves the queue only after write, sync and close succeed. A day file stops at 8 MiB; later rows are dropped and counted. **These files contain real page content. Treat them as private.**

## Serial commands

Most need an authenticated session. Status replies never include message text or capcodes.

| Command | Does |
|---|---|
| `RTL_POCSAG STATUS` | Lock, baud, polarity, codeword counters. No authentication. |
| `RTL_POCSAG_APPSTATS` | Application-layer totals. No authentication. |
| `RTL_POCSAG_TUNE <HZ>` | Tune. |
| `RTL_POCSAG_SCAN`, `RTL_POCSAG_SCAN_STOP` | Start or stop discovery. |
| `RTL_POCSAG_SET_BAUD AUTO\|512\|1200\|2400` | Restrict the baud search. |
| `RTL_POCSAG_SET_POLARITY AUTO\|NORMAL\|INVERTED` | Restrict polarity. |
| `RTL_POCSAG_BURST_RATE STATUS\|2304K\|3072K` | Burst capture width. |
| `RTL_POCSAG_AUTOLOG STATUS\|ON\|OFF\|FLUSH\|BATCH <1..64>` | Auto-log control. `saved=0 until_reboot` means the setting could not be stored. |
| `RTL_POCSAG_PAGE_FILTER`, `_SELECT`, `_VIEW`, `_PROFILE`, `_INSPECT`, `_RESET` | Drive the PAGES inspector. |
| `RTL_POCSAG MESSAGES` | Returns page text. Authentication required. |

The full list is in [the serial reference](https://github.com/hardcoreerik/OrcSDR/blob/main/docs/API_SERIAL_CLI.md).

## What changed

### Weak-signal POCSAG

Bit timing now uses a data-transition tracking loop, stale search bits are discarded when lock is lost, and the DC blocker corner was lowered from about 770 Hz to about 15 Hz. On host tests this gained about 5 to 7 dB. In a cabled sweep on a Tab5 (433.92 MHz, one 30 s case per rate and level, levels calculated rather than measured) page counts were complete from -105 to -120 dBm at all three rates.

### FLEX

A clean-room FLEX decoder at 1600, 3200 and 6400 bit/s, with Chase-2 soft-decision BCH, header checksums, multi-fragment reassembly (including out-of-order and repeated fragments), binary message handling, system information words (SSID, date, time) and group enrolment.

On one 189-second recording from a live 931 MHz system, the Tab5 signal path delivered 80 of 80 pages clean, and the 18 distinct encoded payloads matched SDRangel byte for byte. That is one recording from one system, not a general sensitivity claim. Details: [FLEX cross-decoder benchmark](https://github.com/hardcoreerik/OrcSDR/blob/main/docs/FLEX_CROSS_DECODER_BENCHMARK_2026-12-06.md).

### Finding channels

The embedded US FCC database and area picker, seven band scopes, the carrier-triggered fast scanner, the multi-pass verifier, long dwells, and wideband BURST watch with blind peak discovery.

### Using it

Five tabs, an in-app guide behind the **(i)** button, the channel detail popup, capcode aliases and groups, the five-view inspector, SD auto-log, and a flicker-free dashboard that repaints only what changed.

### Fixes in the latest merge

- BURST keeps every channel when a block is split.
- A FLEX binary fragment first received with a bad checksum is no longer appended twice.
- An auto-log retry never overwrites a replaced file, and a setting that cannot be saved is reported.
- Serial inspector commands no longer draw over another screen; long replies are no longer cut off.
- A failed receiver stop is retried, so a passing USB error cannot leave driver v0.99 stuck.
- Overlapping text is gone: the CHANNELS hint no longer runs under **SCAN ALL**, channel names no longer touch the frequency, and the codeword panel title fits.

## Limits and what is not proven

- Reception depends on your local systems, antenna, gain and terrain. A silent channel is not proof of a fault.
- Live FLEX acceptance rests on a small number of recordings and cabled tests.
- The 3.072 MS/s burst option and some auto-log failure paths (full day file, failed append) have host tests only.
- The FCC database covers the United States only.

## Screens

These are 1280 x 720 captures from a Tab5 running `main` (driver v0.99.0) on 7 December 2026, with an RTL-SDR Blog V3. The CHANNELS, channel details, WATCH, SCAN, BURST and SIGNAL screens include the PR #290 text fixes; the others were taken at commit `10258a54`, just before it. Pager IDs, message content and local licence names are blacked out. The pictures show the interface; they are not a reception measurement.

### LIVE

Just after boot on a quiet channel: newest page, feed, receiver counters, the 8-channel monitoring list and the scan card.

![LIVE](images/pocsag-main/01-live.png)

### PAGES, empty

Filters, AUTO, SAVE SD and CLEAR before anything has been received.

![PAGES, empty](images/pocsag-main/05-pages.png)

### PAGES with the inspector

96 pages held. The TEXT, HEX, BITS, HDR and APP views and the decoding profile sit above the page body. The list and the body are blacked out.

![PAGES with the inspector](images/pocsag-main/12-pages-inspector.png)

### Full message reader

Opened from LIVE; reception continues behind it. Content blacked out. The receiver card shows FLEX 6400 bps.

![Full message reader](images/pocsag-main/13-message-reader.png)

### CHANNELS, local database

Verified channels, protocol and plain/opaque counts.

![CHANNELS, local database](images/pocsag-main/06-channels.png)

### CHANNELS, 931 MHz scope

A band scope, including a channel with RF but no decode.

![CHANNELS, 931 MHz scope](images/pocsag-main/10-channels-931.png)

### Channel details

Tune, watch, rename, notes and hide for one channel.

![Channel details](images/pocsag-main/09-channel-detail.png)

### WATCH mode

The monitoring list being cycled, with progress at the top. The pill reads HOLD here because a busy channel was being held; between holds it reads WATCH n.

![WATCH mode](images/pocsag-main/15-watch.png)

### SCAN mode

SCAN ALL walking the scope, with progress at the top.

![SCAN mode](images/pocsag-main/16-scan.png)

### BURST mode

The pill reads BURST 2.3M and the status line names the capture centre and how many channels are being watched.

![BURST mode](images/pocsag-main/14-burst.png)

### CAPCODES

Saved pager IDs with their frequency and hit counts. The IDs are blacked out.

![CAPCODES](images/pocsag-main/07-capcodes.png)

### SIGNAL

Soft decisions, noise-floor codeword bars, symbol lattice, decoder status and baud/polarity.

![SIGNAL](images/pocsag-main/08-signal.png)

### Frequency keypad

Includes the shortcut to the Home VFO frequency.

![Frequency keypad](images/pocsag-main/11-keypad.png)

### In-app guide, page 1

![In-app guide, page 1](images/pocsag-main/02-guide1.png)

### In-app guide, page 2

![In-app guide, page 2](images/pocsag-main/03-guide2.png)

### In-app guide, page 3

![In-app guide, page 3](images/pocsag-main/04-guide3.png)

## History

The first release of this monitor was verified with an in-house transmitter at 433.920 MHz, 1200 baud (a Cardputer ADV with a CC1101 at -30 dBm), cross-checked on a Flipper Zero. The Flipper application was used only to compare observable behaviour; no code was copied. See [PR #63](https://github.com/hardcoreerik/OrcSDR/pull/63).

![Controlled test: LIVE view of the first release](images/pocsag-live.png)

That picture shows the **earlier** interface with the test message `TEST`.
