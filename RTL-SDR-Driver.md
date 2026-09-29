# RTL-SDR Driver

Applies to the published [v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1).

The release pins **esp_rtl_sdr v0.9.1**, commit `105caa56b9b5ce395a7b4910c6f703c14b83b5d9`. Earlier wiki guidance named v0.7.9 and only Blog V4.

Home identifies receivers such as **RTL V4**, **RTL V4L** and **RTL V3c**. Gain steps, tuner bandwidths and HF routes depend on the receiver. This release includes receiver-specific bandwidth and CB-routing fixes; broad compatibility still depends on the attached dongle and antenna.

See [[Gain and Shared Controls]] for SMART, tuner AGC, manual gain and RTL AGC. Direct sampling bypasses tuner gain. Identity, capabilities and active route determine available controls.

RF Lab distinguishes requested and applied tuner bandwidth. A queued request is not proof of completion. Higher acquisition rates do not automatically provide audio at those rates; normal FM audio remains at 2.4 MS/s.

The driver is a separately maintained clean-room ESP-IDF component. See the [pinned integration contract](https://github.com/hardcoreerik/OrcSDR/blob/1d1bf64bce9d874b1b58ae9690ea9c6540b69ab6/docs/API_ESP_RTL_SDR.md) and [release notes](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) for evidence and limitations.

## Development and verification

[PR #115](https://github.com/hardcoreerik/OrcSDR/pull/115) records the beta.1 package and driver pin. [PR #113](https://github.com/hardcoreerik/OrcSDR/pull/113) records the gain and CB route changes. [PR #121](https://github.com/hardcoreerik/OrcSDR/pull/121) discusses V4L package results; verify its timing and scope before applying those results to another build or receiver. See [[Gain and Shared Controls]] for operating instructions.
