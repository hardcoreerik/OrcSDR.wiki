# Screenshot Catalog

Read [[Documentation and Evidence]] before treating an image as evidence of firmware behavior or RF reception.

The 94 PNGs were captured from the Tab5 at 1280 Ãƒâ€” 720, after five seconds on each page. They came from a local PNG-capable firmware build based on `origin/main` commit [`897c60a`](https://github.com/hardcoreerik/OrcSDR/commit/897c60a3d4941e90756db429794e6b0dafa43064). That commit contains the [v0.3.0-beta.1 release source](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1), but the capture build was **not** the published release binary. The published package was installed afterward.

**Live** means a live device view; it does not claim a successful decode, audible reception or package acceptance. **Demo** means the firmware populated an illustrative state. The raw capture set and full provenance index remain local. SHA-256 values below identify the copied PNG bytes; no image was retouched.

Screens containing saved Wi-Fi names, nearby network identifiers or precise receiver coordinates were held back. The Home captures are included for orientation; their status bar shows only this device's private LAN address, with no password or public endpoint. Two identifier-free Wi-Fi Survey views and a clearly marked demo Connectivity overlay are also included. The special-build Firmware & Updates screen was held back because its update-image status could differ from the release.

The guides link **80 reviewed PNGs**; **14 captures remain local**. Start with [[Home]], [[Getting Started]] and [[Gain and Shared Controls]], then open the guide for the dashboard you use. The inventory below is for tracing a particular screen or verifying an image hash.

## FT8 and ACARS â€” October 26, 2026

Eight unmodified device PNGs are documented in [[FT8 Receiver]] and [[ACARS Monitor]]. These were captured using the serial `FT8 SNAP` PNG command after the user installed v0.5.0-beta.1 through WebBurner. The image hashes identify the exact published bytes; they do not independently establish firmware identity or RF-source provenance.

| Screen | Image | SHA-256 |
| --- | --- | --- |
| FT8 Receiver: Live reception | [PNG](images/2026-10-26/ft8-live.png) | `bd5f41e26cbdb341a9bea3e04a433a20161f19375aeffa12bf5ed039305f7b8f` |
| FT8 Receiver: Decoded messages | [PNG](images/2026-10-26/ft8-decodes.png) | `663887247e3cad6d5f8325ec090a448d0215136f779834f144f2ee0fc5fd8f10` |
| FT8 Receiver: Station map | [PNG](images/2026-10-26/ft8-map.png) | `9cd3592a9324c586908fbdd061a260b6948addce4791907fe44c9b04e96dacef` |
| FT8 Receiver: Band hunter | [PNG](images/2026-10-26/ft8-hunter.png) | `434528b359e15a6824b2dd6afa1eaa0b1a6c750ac7c4116d0f115a8ee825d910` |
| ACARS Monitor: Live messages | [PNG](images/2026-10-26/acars-live.png) | `a72e6e747c9a59699444d5322eca9317b6f259b7d288ce72acf05aa11504a180` |
| ACARS Monitor: Aircraft list | [PNG](images/2026-10-26/acars-aircraft.png) | `db98235da00896ee71c8eb33e7273ece2499c08f51158ae7e4c5c036813f3f00` |
| ACARS Monitor: Receiver activity | [PNG](images/2026-10-26/acars-activity.png) | `4addc1513388cc4c01ec6ed2885712ed581b79f6cc300d82ae2a66fa929cd045` |
| ACARS Monitor: Message detail | [PNG](images/2026-10-26/acars-message.png) | `1059acfb07041e17e51f752dee0eefe41bd69a5fe287e0f8f3cccc00896bde16` |

## Digital Voice — December 1, 2026

Seven unmodified device PNGs are documented in [[Digital Voice]], captured from a development Tab5 on `main` source with a live RTL-SDR dongle and antenna on a local P25 system.

| Screen | File | SHA-256 |
| --- | --- | --- |
| Digital Voice: Discover | [PNG](images/2026-12-01/dv-discover.png) | `51d811fb58d2862ccc02070bc7410cfcb24d871320a80d5aa6ce651ec5d6b1ad` |
| Digital Voice: Scan | [PNG](images/2026-12-01/dv-scan.png) | `4e8c4962428dba356fd5b79c4c39e680ab4d464c82c14f2375b885006004a5ae` |
| Digital Voice: Live | [PNG](images/2026-12-01/dv-live.png) | `581fadac7bd4d1f62d77e1d2ff60a2a09a5da0b39202451c0236844c49d37308` |
| Digital Voice: Last heard | [PNG](images/2026-12-01/dv-last-heard.png) | `59bf4f346cc7c7c58dd8cfc6d1a17b77a54566b255b1ad764914ca459b7d024d` |
| Digital Voice: Systems | [PNG](images/2026-12-01/dv-systems.png) | `77f3494f275095ea5c1922bb57dab1b49b63efd32a3d330a8a3d264f00c4d542` |
| Digital Voice: Signal | [PNG](images/2026-12-01/dv-signal.png) | `6e347591d178ab1b3221398ec379fc0fb79e76f76066ae8914bcb7c9419809c4` |
| Digital Voice: Setup | [PNG](images/2026-12-01/dv-setup.png) | `c3f67ae3be268a87311ff931317fc75d4fb845d124868fdb0b241160f07ab7fd` |

## POCSAG / FLEX — December 7, 2026

Captured over serial from a Tab5 running `main` (driver v0.99.0): `06`, `08`, `09`, `10`, `14`, `15` and `16` with the PR #290 text fixes, the rest at `10258a54`. Pager IDs, message content and local licence names are blacked out after capture; hashes are of the published files. Used in [[POCSAG Pager Monitor]].

| Capture | File | SHA-256 |
|---|---|---|
| `01-live` | [view](images/pocsag-main/01-live.png) | `d022e266391f3ad392b8718adfed2a457458666fc8f80aed719c03679a26f9d0` |
| `02-guide1` | [view](images/pocsag-main/02-guide1.png) | `9487b7ba31bb792c3faabf075d6d915b0c69010062f8341b9e7a2e8e351a916a` |
| `03-guide2` | [view](images/pocsag-main/03-guide2.png) | `947a6374e10acb7eeb6da3e0ccf66616bd416b6b83538e6b0b61450cbd1bc9f2` |
| `04-guide3` | [view](images/pocsag-main/04-guide3.png) | `9c5aad8d9faa7ba1b93184fc50edcdfb9b19c1a246805791b658a46683bc33a4` |
| `05-pages` | [view](images/pocsag-main/05-pages.png) | `da3b0a08e1ae23e322615a8d55db72b542e6ae3853517ff712cac187483f8ee1` |
| `06-channels` | [view](images/pocsag-main/06-channels.png) | `0f6ca6d6cab18f22ad7b99de5a8d5ab296bec2275f81b3eb4b40b5e86da2c8a3` |
| `07-capcodes` | [view](images/pocsag-main/07-capcodes.png) | `d0bad6974db9f4e624b786a3e4d630f3c1b394300fb3a962e833724b1b5f542a` |
| `08-signal` | [view](images/pocsag-main/08-signal.png) | `57e08bf5e8d097f0df49a25f7de9deaa9a2160fabcb27869a192a8f841faaefd` |
| `09-channel-detail` | [view](images/pocsag-main/09-channel-detail.png) | `18eb094d9dc31b5f0ffa1536c01b467baea67c3cb19d9f2e26cacb0c29b8a2cf` |
| `10-channels-931` | [view](images/pocsag-main/10-channels-931.png) | `103c83c6894bb812290d282c200280ea535041e77fb18d9d1b2507bccd9573e0` |
| `11-keypad` | [view](images/pocsag-main/11-keypad.png) | `4513e8858bc3e281c63617b0f5c997aaca59baf5a99ddfa6929c2bf61f9843c6` |
| `12-pages-inspector` | [view](images/pocsag-main/12-pages-inspector.png) | `c39da8431f2c6cdbd0e1b5388b85fd6bfb6f741b76c7b3694a74608f8ed921cf` |
| `13-message-reader` | [view](images/pocsag-main/13-message-reader.png) | `8c67f75e429e2e0e125003245b171d64e38a609c864c60537fa665ffaa4dd0b1` |
| `14-burst` | [view](images/pocsag-main/14-burst.png) | `a2d5b3e1de0540875f5217589958d5b9588111a8804f5ec6b4c29cdf342c774f` |
| `15-watch` | [view](images/pocsag-main/15-watch.png) | `1e857da8f5787e64a72f01a8d420aa4fe09d570a820aaa183355cda3435f1232` |
| `16-scan` | [view](images/pocsag-main/16-scan.png) | `c6ebc943abb8ccd105942bc8578cd42f59779de660f8481f990002149975143e` |

## SSTV — October 26, 2026

Four unmodified device PNGs are documented in [[SSTV Receiver]], using a cabled Pluto Robot36 sample. They show tuning, the retained completed picture, saved images and setup; no screenshot of the partially drawn image is included. The RF level was not freshly measured.

| Screen | Image | SHA-256 |
| --- | --- | --- |
| SSTV: Tune and inspect the signal | [PNG](images/2026-10-26/sstv-tune.png) | `8eadedc26da1471360b4b562ef1ddbf02fc4149a9097ef734a2618a8cef2b889` |
| SSTV: View the received picture | [PNG](images/2026-10-26/sstv-receive.png) | `cedbb31ab1c4e865859e70ffe4c30ca593971f0b14822aa9a5b4bd95548fb2ca` |
| SSTV: Browse received images | [PNG](images/2026-10-26/sstv-images.png) | `5f256ee1113c84f906d1cab86458ecd8b987b50f3aa80991490e8747787fec10` |
| SSTV: Configure detection and storage | [PNG](images/2026-10-26/sstv-setup.png) | `985ffa34a8510abe84a83cc4d0dd220b3706c6830fb9f3971e1bcda84ae8ab9e` |

## Dead Air - October 26, 2026

Six unmodified device captures illustrate [[Dead Air]]. No recorded events or clips are shown; ENV III is unavailable.

| Screen | Image | SHA-256 |
| --- | --- | --- |
| dead-air-audio | [PNG](images/2026-10-26/dead-air-audio.png) | `06c00cc9c1c68f3001c9b20b1a8394f7df7dc660aed291753d28bc35601caa37` |
| dead-air-environment | [PNG](images/2026-10-26/dead-air-environment.png) | `f30b5289599115356918b0e1951e550a0351e785a03bbef86cb44969d2d617dd` |
| dead-air-events | [PNG](images/2026-10-26/dead-air-events.png) | `0ab7496b2762a8e09d852d61db82d0cd5718dc802d7e53c232a5b8fdfd84c972` |
| dead-air-overview | [PNG](images/2026-10-26/dead-air-overview.png) | `a2f0a561f317862e9e5592e9e969b7543071056d6afa829ad909c082ebf1f389` |
| dead-air-review | [PNG](images/2026-10-26/dead-air-review.png) | `f54164b8749a4c62dcff9749de487af3b180f2dd81f48a9b8b0e14a5f9186201` |
| dead-air-spectrum | [PNG](images/2026-10-26/dead-air-spectrum.png) | `4b39a7fc1a8089bee6df8d9d97bce965c917984430419fed85a307450ed12eb2` |

## Complete capture inventory

| Screen | Mode | Public image | SHA-256 |
| --- | --- | --- | --- |
| `adsb.list` | live | [view](images/v0.3.0-beta.1/adsb-list.png) | `b46ec9def987331e136a68d64dc181b988b9bd20cb7cc4c628664fe427619a19` |
| `adsb.radar` | live | Held locally | `1b94afaa035eaa93afd9d498e4f75075fcd1e8eba9df44ec7bfd8048ee8a935b` |
| `adsb.stats` | live | [view](images/v0.3.0-beta.1/adsb-stats.png) | `420a6d5bf67ef69fc1e55a6b5d57a7b2dbe5fe15ccd19742e4561cc288065694` |
| `adsb.target` | live | [view](images/v0.3.0-beta.1/adsb-target.png) | `bb5d95a864a487eeefd004ec56abe88c458a22dac65425357376f1d9ca34f5ba` |
| `airband.live` | live | [view](images/v0.3.0-beta.1/airband-live.png) | `54edf568dacb28e169ff05822cb7d11b55a2b9d3a44a487cbb25272057dfcdb0` |
| `am.capture` | live | [view](images/v0.3.0-beta.1/am-capture.png) | `ef5ec11dc7e2eb4e3dbef5ddf218b4338d9cf953a5ce5248e02a245c2990e062` |
| `am.finder` | live | [view](images/v0.3.0-beta.1/am-finder.png) | `9e619f84f3bcdcde90485c99559281309edbe0d1896d7006bced65014c372c7b` |
| `am.listen` | live | [view](images/v0.3.0-beta.1/am-listen.png) | `62e3ab056ef43521831b594317084d29e57d4a1b78a5a7a13588a04fdb84a414` |
| `am.radio` | live | [view](images/v0.3.0-beta.1/am-radio.png) | `15c7bbf0af734587c5c3728a22fa2c6d1ceaf0751065617e16b624331265910e` |
| `am.scope` | live | [view](images/v0.3.0-beta.1/am-scope.png) | `ef5ec11dc7e2eb4e3dbef5ddf218b4338d9cf953a5ce5248e02a245c2990e062` |
| `am.settings` | live | [view](images/v0.3.0-beta.1/am-settings.png) | `0ee8c90b93b00f937cad4c1f46f2c9f074f2bd24bc01b5941160f1203dd5acc6` |
| `am.spectrum` | live | [view](images/v0.3.0-beta.1/am-spectrum.png) | `5b49c505ccca56689aae416a3edbf8a9403a9001cd793c9446c4c7f44e32eda2` |
| `browse.capture` | live | [view](images/v0.3.0-beta.1/browse-capture.png) | `2f4133586ec106428f718104056aecbd8f9c333b6232891219259338fcbfdd1f` |
| `browse.radio` | live | [view](images/v0.3.0-beta.1/browse-radio.png) | `2713d95f949f2ff98a90d2fd85cbb8b2044cb0407b2b427b09c5f965c21c00e6` |
| `browse.scope` | live | [view](images/v0.3.0-beta.1/browse-scope.png) | `e03f067a04f61d64b91b14274db7289dc9246700f04726721834a76e9de4e884` |
| `cb.activity` | live | [view](images/v0.3.0-beta.1/cb-activity.png) | `80037bb8bfa4c187b7ba0a04d3568507d3dabddead954202ceba0a7c158cf8d8` |
| `cb.capture` | live | [view](images/v0.3.0-beta.1/cb-capture.png) | `03307f68659c54edaea435be683ace98f5902f8cdefa23346eee55b8b5f51110` |
| `cb.channels` | live | [view](images/v0.3.0-beta.1/cb-channels.png) | `d7ef76e7fd12b7f964437846206a7446ee695cdb88cc73e175cdc2164e1a865f` |
| `cb.listen` | live | [view](images/v0.3.0-beta.1/cb-listen.png) | `4044cbd9261d0af56dde45944176941829fcef7ababbaa8391798b486b8dcdd9` |
| `cb.radio` | live | [view](images/v0.3.0-beta.1/cb-radio.png) | `20ece0d377fb924579671e9c0491100c13ec9c0d15cb9e0ab2972a35dfe91640` |
| `cb.scope` | live | [view](images/v0.3.0-beta.1/cb-scope.png) | `24be54b13c48331bd9b91fc5d304577e47865eb81d28d20f780bcbcf658560a5` |
| `cb.setup` | live | [view](images/v0.3.0-beta.1/cb-setup.png) | `822e43d983da34e1bd974fd9e1af1707945fd578faa8b6868aaa16d86562be5a` |
| `cb.spectrum` | live | [view](images/v0.3.0-beta.1/cb-spectrum.png) | `3966f0424979e4bff091321f011b3361a1d23539e5b9847c0c9c8ffab2cfc5c6` |
| `dashboard-menu` | live | [view](images/v0.3.0-beta.1/dashboard-menu.png) | `1cba278456af23e4cd9bca45c88cb352ed6a19f53df78d00e3a6c12834f5579a` |
| `dashboard-menu-page-2` | live | [view](images/v0.3.0-beta.1/dashboard-menu-page-2.png) | `8c1e0afcd7fab1fd76a8322d71263485c379d7eddf35ca4f047afdc716338a3c` |
| `fm.listen` | live | [view](images/v0.3.0-beta.1/fm-listen.png) | `ba8ac27b6bf9f8667b3b9fb238459cc4ea3e759971a8e3c25c9ee67967737401` |
| `fm.rf-health` | live | [view](images/v0.3.0-beta.1/fm-rf-health.png) | `1dc5524f3d0e0e9f3e6a533a2ab6f9bf4278b2ad1df88cf4cd6fecda8805b6af` |
| `fm.settings` | live | [view](images/v0.3.0-beta.1/fm-settings.png) | `ca6bbdfdc41757a2b9af374879ee89a0b94244186ad5406f265b2c236e0e437f` |
| `fm.spectrum` | live | [view](images/v0.3.0-beta.1/fm-spectrum.png) | `575de7990db7ba28033019559cd67c20e30e795151a278b63e8014ffbaa425dd` |
| `fm.station-rds` | live | [view](images/v0.3.0-beta.1/fm-station-rds.png) | `d7e165f2cbdd0a85ec48eb1ab349a2aa5332cec715e3f00fd3673b59cacc1925` |
| `home` | live | [view](images/v0.3.0-beta.1/home.png) | `46061556c4cfd5adea69a08ff786c723bf8b8121bb8ded6f44a96847fcfe2dae` |
| `home-gain` | live | [view](images/v0.3.0-beta.1/home-gain.png) | `fb7e5e1fce43b4244ab617fb7dd446af963056bbaaa258a6003e32fa90c9d030` |
| `lora.map` | live | [view](images/v0.3.0-beta.1/lora-map.png) | `1e233a0c9b3cf0a808db8f4ec1f068f88c44d4a2c1e5e947fc8d09566df4100c` |
| `lora.nodes` | live | [view](images/v0.3.0-beta.1/lora-nodes.png) | `a8f307bb81dcc10317d68b182b70e495653bd43e9225830c6a24ca2a904b3488` |
| `lora.overview` | live | [view](images/v0.3.0-beta.1/lora-overview.png) | `f5c405b62b85f4cce10ae0d48b4854664f1a278765f1c5de8bcda05e3fa67762` |
| `lora.rf-health` | live | [view](images/v0.3.0-beta.1/lora-rf-health.png) | `e70bd9568c55cc3c388ce88180dba2ce6ff0633d9cf35e88bc96ab7b2f4232cb` |
| `lora.traffic` | live | [view](images/v0.3.0-beta.1/lora-traffic.png) | `b2a5e11f2d7fff13548fae448c6eb362ce2083b2c788d4bb6746410a416265c3` |
| `marine.live` | live | [view](images/v0.3.0-beta.1/marine-live.png) | `fb5edca44699bc7bbd317e597ef8ec4467e9a148a59b950fb8bfda6b9d404408` |
| `nav` | demo | Held locally | `cafb7312cc88e9f0e850488fd7332b892cb64717e31ccc949857c7c5f5690139` |
| `overlay.frequency-keypad` | demo | [view](images/v0.3.0-beta.1/overlay-frequency-keypad.png) | `2c088797785c803505a5f3d9c93925bbdba969a556c6df30a95a90592d467453` |
| `overlay.masked-keyboard` | demo | [view](images/v0.3.0-beta.1/overlay-masked-keyboard.png) | `aa3c1a49a8527399c1c4f82e0fd764a60653b90c0f0e27dc87159a648bcfd2ce` |
| `overlay.volume` | demo | [view](images/v0.3.0-beta.1/overlay-volume.png) | `3a3ec7d35103eacdacff57dfa58ed599f76a645b29d0cb8a4121c2b93725e902` |
| `overlay.wifi-scanning` | demo | [view](images/v0.3.0-beta.1/overlay-wifi-scanning.png) | `e8957656eb2617bff0d31cf7b6638aa8188d77ac842ebf72bf4269114cff80e4` |
| `p25.monitor` | live | [view](images/v0.3.0-beta.1/p25-monitor.png) | `a1c2246d13977f30bfb015e36f9e7f7dce9e78fea1f0b675063e4926a2f8177d` |
| `p25.program` | live | [view](images/v0.3.0-beta.1/p25-program.png) | `4a3a244f9c8fc9a577e5a77c17fbb17acc1d970bab543a9733050510a9aae814` |
| `p25.rf-health` | live | [view](images/v0.3.0-beta.1/p25-rf-health.png) | `7dfa6391d3d01c68515998271c9d6b6e0ba87e309bfd78e2d36c4dee77e35475` |
| `p25.spectrum` | live | [view](images/v0.3.0-beta.1/p25-spectrum.png) | `1b0968510e7536aae7bf3b9c8c397858c6e0b86967efde320c77ab0751fe4cd2` |
| `p25.talkgroups` | live | [view](images/v0.3.0-beta.1/p25-talkgroups.png) | `66e791b8c2b377e70b076299dcbc554ab5eaea2c7db9464bda326aef91789506` |
| `pocsag.activity` | live | [view](images/v0.3.0-beta.1/pocsag-activity.png) | `e861b0bd4c192bed4d6c0a5fc36142b638b38a8d326c21086cb6c296ff28f0cc` |
| `pocsag.ids` | live | [view](images/v0.3.0-beta.1/pocsag-ids.png) | `8b91b8783bb74e11976853325740fed8fff71ebdc383055ec2bf40481ec1e5da` |
| `pocsag.live` | live | [view](images/v0.3.0-beta.1/pocsag-live.png) | `3163d616583cdc117f57f32de3babc6da8e7e8080fecd24e0822c0bb8a7ee934` |
| `pocsag.session` | live | [view](images/v0.3.0-beta.1/pocsag-session.png) | `1a78e013b7e7679fc4fdc5c7ff0ba65ef8fea523c0d0df8179fade766876738e` |
| `pocsag.signal` | live | [view](images/v0.3.0-beta.1/pocsag-signal.png) | `cbfe3c7e504218f073cb39fc9504796468c07159da61117c2da571ba13e9a5ca` |
| `rf-lab.controls` | live | [view](images/v0.3.0-beta.1/rf-lab-controls.png) | `49a1353703c2a21c7bc0aa5215bac8f97b5bb97c6b06c45c3a1f86f3a12eb2e4` |
| `rf-lab.live` | live | [view](images/v0.3.0-beta.1/rf-lab-live.png) | `06ae09b6b414a75bbc76fd2de015b95da4e74455280b873303b832d3d996334d` |
| `rf-lab.measurements` | live | [view](images/v0.3.0-beta.1/rf-lab-measurements.png) | `16725f7d6eb922893bf60192c4521f4081e025f5d0774dc1384c4f0ffc51f2b4` |
| `rf-lab.records` | live | [view](images/v0.3.0-beta.1/rf-lab-records.png) | `94e084455d17a72dffd89c61756c6c929e6ebd68fb78c46aca3db1f8d9b245d1` |
| `satellite.live` | live | [view](images/v0.3.0-beta.1/satellite-live.png) | `dc8d96a87b51a989a5012f55a1e6aeb244b10c0cc23c05e4ad93243ef94b647d` |
| `settings.companion` | live | Held locally | `11afd25664b83048b338c442802e156ec4c0dd4cfdeabfad0b849fcdedb5d482` |
| `settings.connectivity` | live | Held locally | `0b29f8fa9be08516f4fa12abe57af63ce347288274217d6e6be0a05fb8c9e060` |
| `settings.data-maps` | live | Held locally | `662c1c99ae5f4bbd724d797bb4b471031999c3bb664f9e2c9e8bb1435afa6cc5` |
| `settings.display-audio` | live | Held locally | `1a59c2cba47f09ba101ac99a4aaf3993c55dd0d7d36198eb77b22d2232d6b948` |
| `settings.firmware-updates` | live | Held locally | `1823c135c9cff83360221083a84573dfd3ea5446cc0c82bdfd9108fde3cfb0d9` |
| `settings.location-adsb` | live | Held locally | `648350c7324ea2bea169031e2701781b1b561e29a582151796fe57f73724b671` |
| `settings.radio-defaults` | live | Held locally | `a6e7a866b334cfd0ac8b747274113bb4665070da39adbb0d55d6bd3e5da198be` |
| `settings.storage` | live | Held locally | `86610c281019a7ea10ddc9ae554e0be6fedea526627c53bae4700d38677a8537` |
| `settings.system` | live | Held locally | `706d6dd5bc0d37177cf8d29db3e257c3c318e8d0d4ffc938f7cc26decb74d070` |
| `shortwave.hunt` | live | [view](images/v0.3.0-beta.1/shortwave-hunt.png) | `b2f55ba419fcf307979369cee8823b0a6cec269d4bd540f6ce45adf083a1f72a` |
| `shortwave.live` | live | [view](images/v0.3.0-beta.1/shortwave-live.png) | `5ca2161d42dbe10653cfdcb8bc54d4ad35a9c73cee535142e1fa6af21237d1a6` |
| `shortwave.logbook` | live | [view](images/v0.3.0-beta.1/shortwave-logbook.png) | `b3a4d30f4fd9e0df5e8767fcb34a44cd9ad8847915ae45bdec6f268f0b1bb987` |
| `shortwave.memory` | live | [view](images/v0.3.0-beta.1/shortwave-memory.png) | `2ae149b6d8bfe8e61f03726a57af4a37460a47f9702d57a60850a98bccd6fac0` |
| `shortwave.on-air` | live | [view](images/v0.3.0-beta.1/shortwave-on-air.png) | `31e45520d3b885b01e47d3376066ee85c56cc5747c7e612e20e8fb8eb40fb337` |
| `utilities.live` | live | [view](images/v0.3.0-beta.1/utilities-live.png) | `3961798c7cc201a7bf2a5bfcde4159ac8d3e516c10958104ad431c28957b5344` |
| `visualizer.audiospec` | live | [view](images/v0.3.0-beta.1/visualizer-audiospec.png) | `b35e2acb7f34d51ab2f3336e6e40c7743e17541bd2a2142202a539f400b3a640` |
| `visualizer.channelizer` | live | [view](images/v0.3.0-beta.1/visualizer-channelizer.png) | `fa8f3b023e15925f18a603f53726f54a93aade60601f567ffc2a33260208781c` |
| `visualizer.constellation` | live | [view](images/v0.3.0-beta.1/visualizer-constellation.png) | `753c7145cd68eea18cc4c4032729aa51ab93f636cf7f15301c14bded0cddd73f` |
| `visualizer.doppler` | live | [view](images/v0.3.0-beta.1/visualizer-doppler.png) | `a4fe556448795e6b7ea57a79c514b8422b82c2037a7a034d56ccfbd5a85a8b73` |
| `visualizer.iqscope` | live | [view](images/v0.3.0-beta.1/visualizer-iqscope.png) | `6ba8c4fc429bafd8b2944053482678965c3e88135d502bde415584c03746aec9` |
| `visualizer.occupancy` | live | [view](images/v0.3.0-beta.1/visualizer-occupancy.png) | `270893b328a5273a5a8f14db629836768a739a84e469187f08b2c64cffd6b271` |
| `visualizer.peakavg` | live | [view](images/v0.3.0-beta.1/visualizer-peakavg.png) | `75959859b22f4f765129139fa819def8389c42599000da70c1b6982ee7640a79` |
| `visualizer.phosphor` | live | [view](images/v0.3.0-beta.1/visualizer-phosphor.png) | `c24014f55f9382a0b094e959dc17784a6682260fbc252135825aec9159b519dc` |
| `visualizer.polar` | live | [view](images/v0.3.0-beta.1/visualizer-polar.png) | `c54538d047bf45800d5523feaec326680726e25a9247a51451a910b807974b1e` |
| `visualizer.spectrum` | live | [view](images/v0.3.0-beta.1/visualizer-spectrum.png) | `07dbf7af1c49ae26cbae32d9622fcc2b1589ff5431239a645efc88f4ad4a61a1` |
| `visualizer.spectrum3d` | live | [view](images/v0.3.0-beta.1/visualizer-spectrum3d.png) | `8ad6fa18d2b56ac7e2ec5460cbcf676377fdaff1a491a1c86d7d7d368f7f938b` |
| `visualizer.waterfall` | live | [view](images/v0.3.0-beta.1/visualizer-waterfall.png) | `a4d1e56ec8c7163d1add63ab6ec31dbf4c7f050b68cd317ed601875b53cffeda` |
| `weather.live` | live | [view](images/v0.3.0-beta.1/weather-live.png) | `2b6df30e4d3841a2d8f857b138249a99a71d4fd4541d28a6221cfb098743e15e` |
| `wifi.channels` | live | Held locally | `10ca4f646d4a952ca06a965d002ef19cbe00dc39d6d36978616139dcb0110cb4` |
| `wifi.csi` | live | [view](images/v0.3.0-beta.1/wifi-csi.png) | `a7586948fb5591697a8b12ee4bb1680f3a4b1cc847433b79346a5bb107e74930` |
| `wifi.devices` | live | Held locally | `73a5a4fff8bae7f45f0d3eace25c79f2e2fc78504aa813bae7f86e9609320d9d` |
| `wifi.overview` | live | Held locally | `ccfa0c0c47dd07229a7e5ec01fd179acb567af537990c9185856212c318cbcb0` |
| `wifi.settings` | live | [view](images/v0.3.0-beta.1/wifi-settings.png) | `29c711ae3a9c41045a6df3a57366d3b1332a94a61f86756987f7d520a2c7f04a` |
| `wx.capture` | live | [view](images/v0.3.0-beta.1/wx-capture.png) | `840854e8a847833f9059545248875e195f743d8d430bcc8bcf550b358f50c997` |
| `wx.radio` | live | [view](images/v0.3.0-beta.1/wx-radio.png) | `5a159d2e1ca317efe3514b8f86ef69762a7a443eeac89194130b7f2211829fc8` |
| `wx.scope` | live | [view](images/v0.3.0-beta.1/wx-scope.png) | `93f3d20e86bf9b89e00e282f5203612b1723a16c96ad4c7991a1ea51d4978422` |

The wiki keeps historical images in `images/` for older documented tests. A historical or demo image must not be read as evidence of current reception.
