<img src="./mark.svg" width="840" alt="DEMIGOD">

**[OmitMeter](https://github.com/0xDemigod/OmitMeter)**

`cart.py` imports `totals.py`. Both files are on disk. Only one is staged.

I maintain OmitMeter to catch that before you commit. It checks Python, JavaScript and TypeScript imports locally and leaves the Git index alone.

[Run the example](https://github.com/0xDemigod/OmitMeter/blob/main/docs/try-it.md#new-module) · [Results and limits](https://github.com/0xDemigod/OmitMeter/blob/main/RESULTS.md) · [Review: the demo changed, the download didn’t](https://github.com/0xDemigod/OmitMeter/pull/3#issuecomment-8282219552)

**Shipped upstream**

[co-op](https://github.com/LeoBernazzoli/co-op/pull/848) · Fixed `crate::` resolution in Rust tests under `src/tests`. [v2.0.8](https://github.com/LeoBernazzoli/co-op/releases/tag/v2.0.8)<br>
[Visum](https://github.com/human-in-command/visum/pull/1419) · Searching for `プロジェクト` now finds `ﾌﾟﾛｼﾞｪｸﾄ` too. [v1.11.0](https://github.com/human-in-command/visum/releases/tag/v1.11.0)<br>
[SaveWise](https://github.com/EricJunior1/savewise-statement-importer/pull/26) · Rejected `1 2.50` instead of silently importing `12.50`. [v0.3.3](https://github.com/EricJunior1/savewise-statement-importer/releases/tag/v0.3.3)
