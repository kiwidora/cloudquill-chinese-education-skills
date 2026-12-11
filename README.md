# CloudQuill Chinese Language Education Skills

**CloudQuill 雲中語｜華語教育 AI 技能資源庫**

發布者：CloudQuill。作者：Hsieh, Chi-Yi（謝奇懿）；機構署名：TCFL/ TCSL NKNU（僅為作者署名資訊，不表示機構背書）。

Publisher: CloudQuill. Author: Hsieh, Chi-Yi (謝奇懿). Author affiliation: TCFL/ TCSL NKNU (attribution only, no institutional endorsement).

Repository: `cloudquill-chinese-education-skills`

> Repository documentation draft — not an approved public release.  
> 此為 GitHub 專案文件草稿；目前沒有已核准的公開安裝包。

AI skills for Chinese language learning, teaching and assessment. Practical workflows for nonnative learners and educators, with explicit quality checks, bounded revision and clear limits.

以華語作為第二語言或外語的教與學為核心，建立可持續擴充、可重複使用的 AI 技能。以語言學及華語教學需求為出發點，透過生成、檢查、修訂及必要的程式驗證提高輸出可追溯性；不把技術檢查等同語言或測量效度。

## Skills / 技能目錄

| ID | 中文 | English | Status |
|---|---|---|---|
| EDU-001 | [TOCFL A1 閱讀自學測驗](skills/cloudquill-tocfl-a1-practice/README.md) | TOCFL A1 Reading Practice | In review / 待發布 |
| EDU-002 | [TOCFL A2 閱讀自學測驗](skills/cloudquill-tocfl-a2-practice/README.md) | TOCFL A2 Reading Practice | In review / 待發布 |
| EDU-003 | [華語初級閱讀教材生成（含插圖）](skills/cloudquill-beginner-reading-material/README.md) | Beginner Chinese Reading Material | In review / 待發布 |
| EDU-004 | [中文錯別字檢查](skills/cloudquill-chinese-typo-check/README.md) | Chinese Typo Check | In review / 待發布 |

## Installation / 安裝

After a skill is approved, download its individual `skill.zip` asset from GitHub Releases. Do not upload this repository's automatically generated Source code ZIP as a skill. Eligible ChatGPT workspaces can upload a custom skill via Plugins → Skills → Add → Upload from your computer. Check permissions, platform scans, required Python/image capabilities and the displayed version. Other hosts and unrestricted account types are not certified.

各項技能正式核准後，從該項 GitHub Release 下載單一 `skill.zip`，再到具備自訂技能上傳權限的 ChatGPT 安裝。GitHub 整庫原始碼 ZIP 不是單一技能安裝包。各宿主與帳號權限、圖片及程式能力可能不同。

## Quality and privacy / 品質及資料保護

Deterministic checks validate structural/lexical or source-anchor constraints. Natural-language and image reviews remain separate and probabilistic. The project does not claim official examination equivalence or certified proficiency. Missing dependencies and failed checks must not silently produce validated learning materials. Do not post identifiable student work, access tokens or confidential materials in public issues.

## Versions / 版本與更新

Each skill has its own version and changelog. Planned release tags: `edu-001-vX.Y.Z`, `edu-002-vX.Y.Z`, and so on. Each approved release will have a `skill.zip` asset and SHA-256 checksum; prior releases are retained for reproducibility and rollback. The project plans to expand its catalog without changing existing skill IDs.

## License, citation and support / 授權、引用及支援

MIT is the selected license for project-owned instructions, code and documentation, pending confirmation of the copyright holder and scope. No effective grant is asserted. Third-party data is excluded. 已選定 MIT 作為自有權利之技能指令、程式及文件的發布授權；仍待權利人及授權範圍確認，尚未生效，第三方資料不適用此選擇。 The [citation metadata](CITATION.cff) records the confirmed author. Cite the exact skill release once available. Maintainer and final rights-holder confirmation remain pending. Vocabulary resources have separate provenance and licensing requirements. See [third-party notices](NOTICE.md). GitHub Issues is the proposed feedback channel; no public support service is promised yet.

This project is independent educational material. TOCFL and HSK references are descriptive; no official endorsement is claimed.

## Vocabulary provenance / 詞表來源

依作者確認，本計畫現有 A1、A2 詞彙資源係以國家教育研究院（國教院，NAER）「臺灣華語文能力基準（TBCL）」詞表為基礎整理而成。A1：第1、1+、2級；A2增量：第2+、3、3+級；A2使用範圍為兩表聯集。分組及擴展形式屬 CloudQuill 教學應用整理，並非官方 TOCFL 詞彙分級。[國教院官方下載頁](https://coct.naer.edu.tw/page.jsp?ID=41) 說明新版及過去版本 TBCL 詞表採 CC BY（姓名標示）授權。原始詞表的確切版本、授權版本及擴展內容的逐項來源仍待核實；不宣稱來自2026修訂版。第三方詞表不納入 MIT。本候選保留既有詞表原始位元組，不替換資料。

According to the author, the existing A1 and A2 vocabulary resources were compiled from the Taiwan Benchmarks for the Chinese Language (TBCL) vocabulary lists developed by the National Academy for Educational Research (NAER). A1 groups Levels 1, 1+, and 2; the incremental A2 list groups Levels 2+, 3, and 3+; A2 uses their union. The grouping and expanded forms are CloudQuill pedagogical adaptations, not an official TOCFL vocabulary classification. The [official NAER download page](https://coct.naer.edu.tw/page.jsp?ID=41) identifies both current and previous TBCL vocabulary lists as CC BY (Attribution). The precise source edition, license version and provenance of additional forms remain to be verified; no claim is made that the lists derive from the 2026 revision. Third-party vocabulary is excluded from MIT. Existing vocabulary bytes are preserved without replacement.
