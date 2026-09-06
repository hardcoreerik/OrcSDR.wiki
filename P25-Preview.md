# P25

> **Status: Work in progress.** P25 Phase I clear voice is verified. OrcSDR detects and mutes encrypted calls but does not decrypt them. Wider system and simulcast compatibility remain in progress, and real-world results depend on the programmed system, signal quality, and local radio conditions.

## Monitor

![P25 monitor screen](images/p25-monitor.png)

Monitor shows the control channel, current voice grant, signal level, and controls for channel selection, survey, hold, skip, and next.

## Spectrum

![P25 spectrum screen](images/p25-spectrum.png)

Use the spectrum view to locate a strong control channel and tune to it.

## Talkgroups and programming

![P25 talkgroups screen](images/p25-talkgroups.png)

The Talkgroups view shows the scan choices for a programmed system. The Program view uses a user-managed `P25.cfg` on the SD card to identify a system and its control channels.

## Health

![P25 RF health screen](images/p25-rf-health.png)

The health view shows signal quality, the configured and selected C4FM/CQPSK demodulator, lock quality, timing and carrier error, frame health, and decoder activity while you test a system.

## Help shape it

If you have a useful P25 configuration, workflow, or field report, [share it with the project](https://github.com/hardcoreerik/OrcSDR/issues/new). Please do not rely on work-in-progress software for critical monitoring.
