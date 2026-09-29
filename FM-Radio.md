# FM Radio

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Screens below were captured on a PNG-capable build based on later `main` source; see [[Screenshot Catalog]].

FM is the best first receiver to try. The live captures below show the real device, including empty or stopped states when no station was playing.

Open **FM** from Home to listen to broadcast radio. Your first goal is simple: hear one familiar station and see its peak on the spectrum.

## Listen

![FM Listen view on the Tab5](images/v0.3.0-beta.1/fm-listen.png)

- **Step âˆ’ / Step +** moves one channel at a time.
- **Seek âˆ’ / Seek +** looks for the next usable station.
- **Enter frequency** opens the keypad when you know the station frequency.
- Use the header volume control for speaker level.

## Gain

Use **SMART** for automatic gain selection, or **MANUAL** and the slider for a fixed setting. Switching to manual keeps the selected level. SMART remains selected across normal retuning. See [[Gain and Shared Controls]] for RTL AGC and volume.

## Find a station visually

![FM Spectrum view on the Tab5](images/v0.3.0-beta.1/fm-spectrum.png)

The spectrum shows signals near the tuned station. Tap a visible peak to tune to it. Use span âˆ’ / + to zoom out or in.

## Read station information

![FM Station and RDS view on the Tab5](images/v0.3.0-beta.1/fm-station-rds.png)

RDS information appears after the radio has a clean lock for a few seconds. You may see the station name, radio text, program identifier, program type, and stereo status. Weak stations may never provide reliable RDS text.

## Check radio health

![FM RF Health view on the Tab5](images/v0.3.0-beta.1/fm-rf-health.png)

Open **RF Health** when audio stutters or the display stops updating. Rising USB overruns, audio underruns, or consumer drops mean the radio path is falling behind.

## Adjust FM preferences

![FM Settings view on the Tab5](images/v0.3.0-beta.1/fm-settings.png)

Use FM Settings for sound, step size, filter bandwidth, spectrum graphics, and recording standby. Use the large **Home** button to return safely.

## Next: make it yours

Try one station you know, then use the spectrum to find a new one nearby. If you get a great resultâ€”or need helpâ€”[share your setup, antenna, location, and a screenshot](https://github.com/hardcoreerik/OrcSDR/issues/new).
