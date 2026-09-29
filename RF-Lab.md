# RF Lab

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Device screenshots below came from a PNG-capable build based on later `main` source; see [[Screenshot Catalog]].

> **Status: Implemented test bench.** RF Lab is for observing and recording
> the live receiver path; it is not a calibrated lab instrument by default.

RF Lab exposes the same live analyzer used by OrcSDR. It is useful when you
need more than a listening dashboard: compare signal conditions, make a short
recording, or investigate transport health.

## First use

Establish that FM reception works, open **RF Lab → Live**, and confirm the source is live before interpreting measurements. Save a short record to SD only when needed; these readings are relative until calibrated.

## Live view

The **Live** page shows spectrum and waterfall plus the strongest signal,
noise floor, SNR, channel power, occupied bandwidth, frequency error,
clipping, DC offset, and I/Q balance. Values are dBFS unless you have set a
known reference source and completed the reference estimate workflow.

## Pages

RF Lab has **Live**, **Controls**, **Measurements** and **Records** pages. The device captures below show those views, including a no-source state.

## Controls

The **Controls** page can request frequency changes, sample-rate changes, PPM
correction, gain mode, tuner gain, RTL digital AGC, and bias tee where the
driver advertises support. Requests are asynchronous and display their accepted
software state; they are not a substitute for bus-level proof of a hardware
register write.

**NEXT BW** cycles tuner filter widths offered by the receiver and distinguishes requested from applied bandwidth. Rates up to 3.2 MS/s are experimental; normal FM audio remains at 2.4 MS/s. See [[Gain and Shared Controls]].

Do not enable bias tee with a DC-short load connected. The interface requires a
deliberate hold before it queues the request.

## Measurements and records

Use a snapshot or timed run to collect readings at 5 Hz. Completed sessions are
stored on the SD card under:

```
/orcsdr/rf_lab/<session>/
```

Each completed session contains:

- `readings.csv` â€” timestamped measurements and markers.
- `screen.bmp` â€” captured screen image.
- `session.json` â€” configuration, driver/runtime data, result, and artifact
  names.

If the source disappears during a run, the session is marked inconclusive
rather than silently treated as a valid measurement.

## Start safely

1. Start with the default gain and a known signal.
2. Confirm the source is live and counters are stable.
3. Make a short snapshot or 10-second run.
4. Review the record on SD before drawing conclusions.

For an everyday receiver check, [[FM Radio]] and its RF Health view remain the
quickest first test.

Known issue: [#116](https://github.com/hardcoreerik/OrcSDR/issues/116) includes bias-tee ordering while an enable request is pending. Do not rely on leaving RF Lab to cancel an in-flight enable request.

## Screens on the Tab5

These are actual 1280 × 720 Tab5 captures from 29 September 2026, using PNG-capable source `897c60a`. They show the interface, not proof of reception. **Live** and **demo** refer to capture mode; the source is newer than the published release binary. See [[Screenshot Catalog]] for file hashes and provenance.

The four RF Lab pages come first, followed by its visualizers.

### Live (live)

![Live view on Tab5, live capture](images/v0.3.0-beta.1/rf-lab-live.png)

### Controls (live)

![Controls view on Tab5, live capture](images/v0.3.0-beta.1/rf-lab-controls.png)

### Measurements (live)

![Measurements view on Tab5, live capture](images/v0.3.0-beta.1/rf-lab-measurements.png)

### Records (live)

![Records view on Tab5, live capture](images/v0.3.0-beta.1/rf-lab-records.png)

### Visualizers

### Spectrum (live)

![Spectrum view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-spectrum.png)

### Waterfall (live)

![Waterfall view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-waterfall.png)

### Phosphor (live)

![Phosphor view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-phosphor.png)

### 3D Spectrum (live)

![3D Spectrum view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-spectrum3d.png)

### Constellation (live)

![Constellation view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-constellation.png)

### I/Q Scope (live)

![I/Q Scope view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-iqscope.png)

### Polar (live)

![Polar view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-polar.png)

### Occupancy (live)

![Occupancy view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-occupancy.png)

### Peak and Average (live)

![Peak and Average view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-peakavg.png)

### Doppler (live)

![Doppler view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-doppler.png)

### Channelizer (live)

![Channelizer view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-channelizer.png)

### Audio Spectrum (live)

![Audio Spectrum view on Tab5, live capture](images/v0.3.0-beta.1/visualizer-audiospec.png)

## Development and verification

[PR #29: RF Lab dashboard](https://github.com/hardcoreerik/OrcSDR/pull/29) records the integrated bench. It does not establish calibrated RF measurements. The [published release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) identifies the installed package. A merged PR or source test alone does not establish live reception on every setup. Screenshots from the later capture build are identified in [[Screenshot Catalog]].
