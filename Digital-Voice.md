# Digital Voice

Digital Voice is the OrcSDR scanner for **DMR, NXDN and P25 Phase I** on the Tab5. One dashboard finds digital signals, scans a saved list, follows P25 trunked calls, shows who was heard, and records what it learns. It is receive-only.

> **Status:** merged into `main` in [PR #271](https://github.com/hardcoreerik/OrcSDR/pull/271) and not yet in a published release. The screenshots below are unmodified 1280 × 720 captures from a development Tab5 (COM17) on 1 December 2026, using `main` source, an RTL-SDR dongle and an outdoor antenna on a local P25 system. They show the interface and real decoded control-channel traffic; they do not establish reception on other systems, antennas or dongles. See [[Screenshot Catalog]].

## What it can and cannot do

| Area | State |
| --- | --- |
| DMR and NXDN | Detected and decoded; identity fields appear only when they pass integrity checks. |
| P25 Phase I | Control channel, grants, talkgroups and unit IDs decoded (C4FM and CQPSK/LSM paths). Clear voice is followed and played. |
| P25 encrypted calls | Detected and muted; the algorithm and key ID are shown. OrcSDR does not decrypt anything. |
| P25 Phase II (TDMA) | Grants are shown but not followed. Phase II voice is not decoded. |
| Simulcast (CQPSK/LSM) sites | The decoder exists and replays a recorded capture; it has not yet been proven on a live simulcast site. |
| Names | Talkgroup labels come only from your SD card files or from what the system itself sends. Nothing is guessed. |

The old standalone **P25** screen is gone. **Home > P25** opens Digital Voice.

## The seven tabs

### DISCOVER

Sweeps the bands ticked in SETUP when you tap **START DISCOVERY** and lists what it finds on the right. **SAVE TO LIST** adds the verified channels to your scan list. A candidate is not an identity: it is promoted only when the decoder verifies it.

![Digital Voice, Discover tab](images/2026-12-01/dv-discover.png)

### SCAN

Visits the saved channel list (or a type you pick with **TYPE**). The panel shows the channel number, pass time, and a ladder from **CANDIDATE** to **SYNC**, **INTEGRITY**, **IDENTITY** and **RECORDED**. When the scan reaches a P25 control channel it stays there to catch grants (default 30 s, set in SETUP) so DMR and NXDN entries in the same list still get their turn. **HOLD** pauses on the current channel; **SKIP** moves on.

![Digital Voice, Scan tab on a P25 control channel](images/2026-12-01/dv-scan.png)

### LIVE

What is being heard now: frequency, protocol, NAC, talkgroup (with its name when a file on the SD card has one), source unit, the spectrum and waterfall, signal diagnostics and decoder badges. **HOLD** also binds a talkgroup: the one playing, or the next one that is followed.

![Digital Voice, Live tab showing P25 Phase I on a control channel](images/2026-12-01/dv-live.png)

### LAST HEARD

Validated events in order, with the selected event's protocol, source, destination and evidence level. Unknown fields stay **UNKNOWN**; there are no guessed times, aliases or IDs.

![Digital Voice, Last Heard tab](images/2026-12-01/dv-last-heard.png)

### SYSTEMS

Systems seen on the air, with talkgroup and unit counts. **SAVE CHANNEL** keeps a channel in your scan list; **FOLLOW** tunes it. The database counters show how many systems, talkgroups and units OrcSDR has recorded.

![Digital Voice, Systems tab](images/2026-12-01/dv-systems.png)

### SIGNAL

A spectrum and waterfall with level, symbols and an I/Q scope. For P25 it adds the lock quality, the demodulator in use, control-message counts (**TSBK OK / BAD**) and **CLIPPING**. High clipping means the dongle is overloaded by a strong nearby signal; decoding can still work, but lowering the gain helps.

![Digital Voice, Signal tab](images/2026-12-01/dv-signal.png)

### SETUP

Receiver and P25 controls. All of these persist.

![Digital Voice, Setup tab](images/2026-12-01/dv-setup.png)

| Control | What it does |
| --- | --- |
| **P25 ADD CHANNELS** | Puts the active system's control channels on the scan list. |
| **P25 FOLLOW** | Follows clear voice grants to the voice channel and returns afterward. |
| **P25 SKIP ENC** | Skips encrypted talkgroups for 30 s. |
| **P25 DEMOD** | AUTO, C4FM or CQPSK. Leave on AUTO unless diagnosing. |
| **P25 CONTROL DWELL** | 15, 30, 60 or 120 s, or never leave a control channel. |
| **P25: &lt;system&gt;, IMP, DEL** | Cycle installed systems, import `/orcsdr/p25-import.cfg`, delete the active one (tap twice). |
| **MONITOR, DENSITY** | Which protocols decode, and how thoroughly discovery looks. |
| **LOG DATA, SAVE DMR SPEECH** | Record events and decoded clear DMR calls to the SD card. |
| **SCAN BANDS** | The bands used by the scan plan. |

## Monitor a P25 system

1. Install the system on the SD card (see below), open **SETUP**, pick it with the **P25:** button and tap **P25 ADD CHANNELS**.
2. Open **SCAN** and tap **START SCAN**. The receiver reaches the control channel and shows the system identity.
3. A clear voice grant sends the receiver to the voice channel; after the call it returns to the control channel. Encrypted calls stay muted.
4. Open **LIVE** to see the talkgroup and source, and **SIGNAL** for lock quality.

## Where the names come from

Talkgroup and system names are never built into the firmware and are not read from the radio signal. They come from files you put on the SD card:

- `/orcsdr/systems/<id>/system.cfg`, with `protocol=p25`, is the format the planned web database builder will write. It sits next to `sites.csv` (control channels) and an optional `talkgroups.csv` (`id,label[,category,flags]`).
- `/orcsdr/p25/<id>/profile.cfg` is the earlier format and still works. Its `talkgroup=ID,Label` lines are loaded with no practical limit (tested to 20,000 entries).

The system's own WACN, system ID and NAC are read from the air. An unknown talkgroup ID is still shown as its number. To install files, copy the folder to the card root with a computer; no zip file is unpacked on the Tab5.

## Serial commands

| Command | Purpose |
| --- | --- |
| `RTL_UI OPEN DIGITAL_VOICE` | Opens the dashboard. `P25` opens it too. |
| `RTL_DV SCAN START\|STOP\|STATUS` | Start, stop or report the scan. |
| `RTL_DV FOLLOW` | Follow the selected system. |
| `RTL_DV P25`, `RTL_DV P25 IMPORT` | Report P25 settings; import `/orcsdr/p25-import.cfg`. |
| `RTL_DV NAMES [RELOAD\|FIND <id>]` | Report, reload or look up talkgroup names. |
| `RTL_DV MASK <n>` | Select decoders (DMR 1, NXDN 2 and 4, P25 8). |
| `RTL_DV STATUS`, `RTL_DV SPEC`, `RTL_DV AUDIO STATUS` | Receiver, spectrum and audio state. |
| `RTL_P25_PROFILE_LIST\|SELECT\|IMPORT` | Manage P25 profiles; see [[Serial Command Reference]]. |

## Troubleshooting

- **RECEIVER ERROR** after a restart: stop the scan, press **START SCAN** again. If it persists, confirm the dongle is detected (`RTL_SDR_STATUS`) and see [[Troubleshooting]].
- **CLIPPING above 30 %** on a strong site: the dongle is overloaded. Reduce gain; do not expect a fixed gain to suit every antenna and location.
- **No names:** check the system file is on the card, then **SETUP > P25: system** and `RTL_DV NAMES RELOAD`.
- **Encrypted talkgroups silent:** intended. OrcSDR mutes them and does not decrypt.

See also [[P25 Radio]] for the earlier P25 profile format and import errors, and [[Gain and Shared Controls]].
