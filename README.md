![DEMIGOD](./demigod.png)

<p align="center">
  <a href="https://github.com/0xDemigod/OmitMeter"><strong>OmitMeter</strong></a> &nbsp; / &nbsp;
  <a href="#patches">Patches</a> &nbsp; / &nbsp;
  <a href="https://github.com/pulls?q=is%3Apr+author%3A0xDemigod+is%3Amerged+-user%3A0xDemigod">Merge log</a>
</p>

### OmitMeter

A clean checkout doesn't get your untracked files.

```diff
  shop/cart.py:1    from .totals import subtotal
- shop/totals.py    missing from the commit
+ git add shop/totals.py
```

Local pre-commit checks for Python, JavaScript and TypeScript. Reads the Git index. Never runs the project.

[Source](https://github.com/0xDemigod/OmitMeter) · [Reproduce the miss](https://github.com/0xDemigod/OmitMeter/blob/main/docs/try-it.md#new-module) · [Benchmarks & blind spots](https://github.com/0xDemigod/OmitMeter/blob/main/RESULTS.md)

### Patches

| Merged | Before | After |
| :--- | :--- | :--- |
| [co-op #838](https://github.com/LeoBernazzoli/co-op/pull/838) | A cold start could record a decision against an empty graph. | Wait for the first scan. Record nothing on timeout. |
| [SaveWise #19](https://github.com/EricJunior1/savewise-statement-importer/pull/19) | Two `Amount` columns. The first won silently. | Require an explicit column. Keep row data out of errors. |
| [Visum #1419](https://github.com/human-in-command/visum/pull/1419) | Searching for `プロジェクト` missed `ﾌﾟﾛｼﾞｪｸﾄ`. | Match both forms. Preserve the original text. |
| [CloudEmu #2444](https://github.com/stackshy/cloudemu/pull/2444) | A single Azure Tables page returned 1,001 rows. | Cap it at 1,000. Resume at the next match. |
