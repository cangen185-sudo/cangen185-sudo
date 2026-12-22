# cangen185-sudo

I work on desktop integrations and data handling in open-source developer tools. I like tracking down bugs that are easy to miss, from a theme switch that overwrites a saved setting to a CSV reader that quietly turns `NA` into a missing value.

**[68 merged pull requests](https://github.com/search?q=is%3Apr+author%3Acangen185-sudo+is%3Amerged&type=pullrequests) across 26 repositories** · [44 outside beautiCode](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Acangen185-sudo+-repo%3Astarsstreaming%2FbeautiCode&type=pullrequests) · As of December 22, 2026

## Maintenance work at [beautiCode](https://github.com/starsstreaming/beautiCode)

As a collaborator, I’ve worked on compatibility across Codex Desktop, WorkBuddy, Doubao Work and DeepSeek Harness. [24 of my pull requests have merged](https://github.com/search?q=repo%3Astarsstreaming%2FbeautiCode+is%3Apr+is%3Amerged+author%3Acangen185-sudo&type=pullrequests) as of December 22, 2026.

- **Integrating overlapping fixes.** I merged [the project owner’s compatibility patch](https://github.com/starsstreaming/beautiCode/pull/121) and [documented how five related pull requests fit together](https://github.com/starsstreaming/beautiCode/pull/122), including how the installer preserves existing user settings.
- **Following up on older proposals.** I closed the earlier [Doubao Work](https://github.com/starsstreaming/beautiCode/pull/103) and [WorkBuddy](https://github.com/starsstreaming/beautiCode/pull/104) pull requests with notes on what reached the main branch, what was still missing and where to report problems.
- **Testing theme switches.** Saving theme A while switching to B could overwrite A’s wallpaper. I [fixed the timing issue and added five regression tests](https://github.com/starsstreaming/beautiCode/pull/132). Four failed on the old implementation. All five passed after the fix.

## Selected contributions to other projects

| Project | What I changed |
| --- | --- |
| [Google LangExtract](https://github.com/google/langextract/pull/556) | [Reported a CSV parsing bug](https://github.com/google/langextract/issues/558) and fixed it so literal values like `NA`, `NULL` and IDs with leading zeros survive import. |
| [ByteDance DeerFlow](https://github.com/bytedance/deer-flow/pull/6334) | Preserved escaped newlines in JSON tool arguments when parsing MindIE responses. |
| [Apache ShardingSphere](https://github.com/apache/shardingsphere/pull/40201) | Kept internal sorting columns out of the result metadata sent to PostgreSQL clients. |
| [Ant Design](https://github.com/ant-design/ant-design/pull/59482) | Fixed a scroll-to-top action that also moved the target window horizontally. |

## My projects

- [LifeOS](https://github.com/cangen185-sudo/lifeos) — A local-first task planner with time tracking and JSON backups. Built with React, TypeScript and IndexedDB.
- [Campus Agent Lab](https://github.com/cangen185-sudo/campus-agent-lab) — A Python and Streamlit toolkit for reading project READMEs, checking Java and C exercises, and organizing study notes.

<details>
<summary>中文简介</summary>

我在开源项目里主要做桌面客户端适配、数据处理和回归测试。在 [beautiCode](https://github.com/starsstreaming/beautiCode) 项目中，我参与了多客户端兼容修复，合并过其他作者的代码，也负责整理和关闭已有替代方案的 PR。

比如，用户在保存主题 A 的同时切换到主题 B，两次操作都显示成功，重新打开 A 却看到了 B 的壁纸。我把这个问题写成了可重复运行的测试，复现过程和修复记录都在 [#132](https://github.com/starsstreaming/beautiCode/pull/132)。

</details>
