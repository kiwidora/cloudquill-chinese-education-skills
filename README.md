# CloudQuill Chinese Language Education Skills

**CloudQuill 雲中語｜華語教育 AI 技能資源庫**

發布者：CloudQuill。作者：Hsieh, Chi-Yi（謝奇懿）；機構署名：TCFL/ TCSL NKNU（高雄師範大學華語文教學研究所）。

Publisher: CloudQuill. Author: Hsieh, Chi-Yi (謝奇懿). Author affiliation: TCFL/ TCSL NKNU.

Repository: `cloudquill-chinese-education-skills`

AI skills for Chinese language learning, teaching and assessment. Practical workflows for nonnative learners and educators, with explicit quality checks, bounded revision and clear limits.

以華語作為第二語言或外語的教與學為核心，建立可持續擴充、可重複使用的 AI 技能。以語言學及華語教學需求為出發點，透過生成、檢查、修訂及必要的程式驗證提高輸出可追溯性；不把技術檢查等同語言或測量效度。

## Skills / 技能目錄

| ID | 中文 | English | Version / 版本 | Status |
|---|---|---|---|---|
| EDU-001 | [TOCFL A1 閱讀自學測驗](skills/cloudquill-tocfl-a1-practice/README.md) | TOCFL A1 Reading Practice | — | Upcoming / 待發布 |
| EDU-002 | [TOCFL A2 閱讀自學測驗](skills/cloudquill-tocfl-a2-practice/README.md) | TOCFL A2 Reading Practice | — | Upcoming / 待發布 |
| EDU-003 | [華語初級閱讀教材生成（含插圖）](skills/cloudquill-beginner-reading-material/README.md) | Beginner Chinese Reading Material | — | Upcoming / 待發布 |
| EDU-004 | [中文錯別字檢查](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases/tag/edu-004-v1.0.1-rc.3) | Chinese Typo Check | **`1.0.1-rc.3`** | **Released (RC) / 已公開（候選版）** |

## Available download / 現已開放下載

### EDU-004 — 中文錯別字檢查 / Chinese Typo Check

**Version / 版本：** `1.0.1-rc.3`  
**License / 授權：** MIT

針對中文文本進行錯別字檢查，僅指出確有依據的錯字並提出最小幅度的修正，不進行一般潤飾或改寫。適用於繁體及簡體中文文本。

Identify genuine Chinese-character typos and suggest minimal corrections without rewriting or general language polishing. Supports Traditional and Simplified Chinese texts.

- **[Download skill / 下載技能安裝包](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases/download/edu-004-v1.0.1-rc.3/skill_edu004_1.0.1.zip)**
- [Release information / 版本資訊](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases/tag/edu-004-v1.0.1-rc.3)
- [MIT LICENSE / 授權文件](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases/download/edu-004-v1.0.1-rc.3/LICENSE)

`rc` denotes a release candidate. / `rc` 表示公開發布候選版本，並非正式穩定版。

## Installation / 安裝

Download the individual installation ZIP of an available skill from its GitHub Release. For EDU-004, use `skill_edu004_1.0.1.zip`. Do not upload this repository's automatically generated Source code ZIP as a skill. Eligible ChatGPT workspaces can upload a custom skill via Plugins → Skills → Add → Upload from your computer. Check the displayed version, permissions and required runtime capabilities. Availability may vary by host and account.

請由已公開技能的 GitHub Release 下載對應的獨立 ZIP 安裝包（EDU-004：`skill_edu004_1.0.1.zip`），再到具備自訂技能上傳權限的 ChatGPT，依「外掛程式 → 技能 → 新增 → 從電腦上傳」安裝。請確認顯示的版本、帳號權限及所需執行能力。GitHub 自動生成的 Source code ZIP 並非單一技能安裝包。各宿主與帳號支援情形可能不同。

## Quality and privacy / 品質及資料保護

Deterministic checks validate structural/lexical or source-anchor constraints. Natural-language and image reviews remain separate and probabilistic. The project does not claim official examination equivalence or certified proficiency. Missing dependencies and failed checks must not silently produce validated learning materials. Do not post identifiable student work, access tokens or confidential materials in public issues.

## Versions / 版本與更新

Each skill has its own version and changelog. Release tags identify the skill and version (for example, `edu-004-v1.0.1-rc.3`). Download the named skill installation asset, and check its SHA-256 checksum where provided. Refer to [GitHub Releases](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases) for available versions and release notes. The catalog can be expanded without changing existing skill IDs.

各項技能採獨立版本與更新紀錄。版本標籤包含技能編號與版號，例如 `edu-004-v1.0.1-rc.3`。請在 GitHub Releases 查閱可用版本、更新說明及安裝包，並於提供 SHA-256 時核對檔案完整性。未來新增技能時保留既有技能編號。

This project is independent educational material. TOCFL and HSK references are descriptive; no official endorsement is claimed.

## License and attribution / 授權與署名

EDU-004 的原創技能指令、程式及說明文件採 [MIT License](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases/download/edu-004-v1.0.1-rc.3/LICENSE) 授權。Copyright (c) 2026 Hsieh, Chi-Yi（謝奇懿）。此授權範圍不包括其他技能的第三方詞表；詞表資源依其原有授權及來源聲明處理。

The original skill instructions, code and documentation of EDU-004 are licensed under the [MIT License](https://github.com/kiwidora/cloudquill-chinese-education-skills/releases/download/edu-004-v1.0.1-rc.3/LICENSE). Copyright (c) 2026 Hsieh, Chi-Yi. This license does not extend to third-party vocabulary resources in other skills, which remain subject to their respective licenses and attribution requirements.

## Vocabulary provenance / 詞表來源

本計畫現有 A1、A2 詞彙資源係以國家教育研究院（國教院，NAER）「臺灣華語文能力基準（TBCL）」詞表為基礎整理而成。A1：第1、1+、2級；A2增量：第2+、3、3+級；A2使用範圍為兩表聯集。分組及擴展形式屬 CloudQuill 教學應用整理，並非官方 TOCFL 詞彙分級。[國教院官方下載頁](https://coct.naer.edu.tw/page.jsp?ID=41) 說明新版及過去版本 TBCL 詞表採 CC BY（姓名標示）授權。
According to the author, the existing A1 and A2 vocabulary resources were compiled from the Taiwan Benchmarks for the Chinese Language (TBCL) vocabulary lists developed by the National Academy for Educational Research (NAER). A1 groups Levels 1, 1+, and 2; the incremental A2 list groups Levels 2+, 3, and 3+; A2 uses their union. The grouping and expanded forms are CloudQuill pedagogical adaptations, not an official TOCFL vocabulary classification. The [official NAER download page](https://coct.naer.edu.tw/page.jsp?ID=41) identifies both current and previous TBCL vocabulary lists as CC BY (Attribution).
