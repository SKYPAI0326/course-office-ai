# 辦公室 AI 工具實務應用 — 獨立課程倉庫指南（SSOT）

本倉庫（`https://github.com/SKYPAI0326/course-office-ai`）為此課程的**唯一真相來源（Single Source of Truth）**。

- **線上講義（GitHub Pages）**：https://skypai0326.github.io/course-office-ai/
- **課程總覽入口**：https://skypai0326.github.io/courses/index.html
- **站內搜尋頁**：https://skypai0326.github.io/courses/search.html

## 核心協作規則（所有 LLM 必讀）

1. **直接在本倉庫開發與發布**：推送至 `main` 即自動部署至上方 GitHub Pages 網址。
2. **禁止回改舊單體倉庫**：`SKYPAI0326/courses` 內的 `courses/office-ai/` 現僅為自動轉址空殼（用於維持學員舊連結不中斷），**請勿再回頭編輯舊倉庫裡的該課檔案**。
3. **跨站與 SEO 連結規範**：
   - 返回課程總覽入口連結：使用 `https://skypai0326.github.io/courses/index.html`（禁止使用 `../../index.html`）。
   - 返回搜尋頁連結：使用 `https://skypai0326.github.io/courses/search.html`。
   - 連往其他課程：使用 `https://skypai0326.github.io/courses/courses/<other-slug>/...`（若對方已拆倉會自動轉址，不需回頭改寫）。
   - `<link rel="canonical">`（與 `og:url`）：必須指向 `https://skypai0326.github.io/course-office-ai/...`。
4. **密碼關卡相容性**：若本課頁面採用頁內 inline SHA-256 + `sessionStorage` 關卡，因與 `skypai0326.github.io` 同源，維持既有實作即可正常運作。
5. **大綱、教案與設計規範**：本課之課程大綱（`_outlines/`）與教案（`_lessons/office-ai/`）已隨拆倉一併遷入本倉庫，請以本倉為準；共用設計規範（`_規範/design-tokens.md`）與全站檢查工具（`docs/lint-page.py`）仍可從本機舊 `courses` 倉庫唯讀參考。

## 內部教案與規劃文件位址（2026-12-14 公私分離）
- 本課程講師教案（`_lessons/`）與內部品質關卡／規劃文件已於 `2026-12-14` 依公私分離原則遷入私有倉庫：
  - https://github.com/SKYPAI0326/private-course-lessons/tree/main/course-office-ai
- 公開倉僅保留學員講義頁面、公開資源與 `_outlines/` 大綱。
