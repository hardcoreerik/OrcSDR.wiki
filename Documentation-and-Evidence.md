# Documentation and Evidence

This wiki is the primary operating guide for the [published v0.3.0-beta.1 release](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1). Start with [[Getting Started]] if you own a Tab5, or [[Home]] for the dashboard map. The [older Pages guide](https://hardcoreerik.github.io/OrcSDR/) retains technical reference but may describe an earlier package.

## Read a feature claim

Each dashboard page explains what to do first, what its views and controls mean, and what is still limited. Its **Development and verification** section links a few decisive sources. Read the claim on the page together with the linked source and its date; a link does not automatically validate every behavior in a later release.

| Evidence | What it establishes | What it does not establish |
| --- | --- | --- |
| [Release asset and notes](https://github.com/hardcoreerik/OrcSDR/releases/tag/v0.3.0-beta.1) | The published package and its stated release scope | That every receiver and antenna combination works |
| Merged PR or permanent commit | A change entered source history | That the exact package was flashed or tested on hardware |
| Host test | A behavior passed in its test environment | Reception, audio quality or RF performance on a Tab5 |
| Device screenshot | The displayed interface at capture time | Decoded traffic or successful reception unless separately measured |
| Hardware or RF record | A result on the stated firmware, receiver, antenna, band and setup | General performance on other setups or later builds |
| Issue or discussion | A reported symptom, question or proposed direction | A fix or accepted behavior by itself |

The [project status record](https://github.com/hardcoreerik/OrcSDR/blob/main/PROJECT_STATUS.md) tracks current evidence boundaries and can describe source newer than beta.1. The [[Screenshot Catalog]] records the 29 September device capture build, live/demo labels, image hashes and withheld sensitive views. Its PNG-capable capture build was separate from the published release binary.

## Follow a source link

The footnotes use explicit clickable URLs because GitHub [does not autolink shorthand issue and PR references in wikis](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls). A full commit URL is stable; a branch name can move or disappear. Open or closed-but-unmerged work is labeled as context, never presented as released behavior. Review comments are linked only when the exact comment explains a still-current claim.

For offline reading or AI-assisted review, [clone this wiki as Markdown](https://github.com/hardcoreerik/OrcSDR.wiki.git). The firmware repository and wiki are separate Git repositories, so cloning the firmware alone does not include these pages. Begin at `Home.md`, follow `_Sidebar.md`, and use this page and [[Screenshot Catalog]] to interpret claims and images. A public AI search result may lag the latest wiki revision; check the linked release and page history for time-sensitive facts.
