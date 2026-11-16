---
name: functional-reading
description: Functional-reading 專案的跨裝置／跨 AI 交接手冊。本檔是唯一最新事實來源，讓別的裝置或別的 AI 框架「只讀這一份」就能完整掌握並接手。涵蓋：repo 定位、list 連結整理工作流、HTML 說明頁與互動 demo 生成、總覽首頁、GitHub Pages 發布、commit 訊息、原創小工具、各子資料夾用途。
---

# Functional-reading 交接手冊

> 本檔 = 跨裝置／跨 AI 的交接文件、唯一最新事實來源。換電腦、換 AI 框架（Claude Code / Codex / Cursor…）接手本專案前，只讀這一份即可完整掌握。與實檔衝突時以實檔為準，並回來更正本檔。
> 本檔最後以實檔對照更新於 2026-11-16。

## GitHub About（倉庫一句話描述）

收藏／實測網路上各種 AI・前端・3D 工具的筆記集：每個工具一個資料夾（README 筆記＋自製 index.html 說明／互動 demo 頁），另含幾個原創小工具，整站以 GitHub Pages 發布成卡片牆。

---

## 1. 定位

- 這是一個**「收藏／索引」型的靜態網站專案**，不是單一可執行應用程式。
- 工作循環：在 Threads／GitHub 上看到工具 → 把網址丟進 `list.txt` → 逐則讀懂（含留言）→ 用自己的話整理成 `README.md` 筆記 ＋ 自製 `index.html` 說明／互動頁 → 更新根目錄總覽首頁 → 推上 GitHub，由 GitHub Pages 自動發布。
- `list.txt` 的角色＝**待整理的原始連結清單（收件匣）**，不是程式輸入；整理完的成果是各子資料夾。
- 另含少數**原創小工具**（photo-to-3d、euphorbia-3d、ascii-ocean、pixel-koi），是真正可在瀏覽器執行的單檔網頁。
- GitHub repo：`https://github.com/jzx0930/Functional-reading`（branch `main`）
- 線上網站（GitHub Pages）：`https://jzx0930.github.io/Functional-reading/`

## 2. 技術棧與架構

- 純前端、**無建置、無後端、無套件安裝**。每個頁面都是自足（single-file）的 `index.html`（內嵌 CSS/JS）。
- 互動 demo 用原生 CSS / Canvas / WebGL；3D 用 Three.js r128（CDN：`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`），自寫 pointer 拖曳旋轉＋wheel 縮放，不依賴 OrbitControls。
- photo-to-3d 另用瀏覽器內 AI 深度推論（Depth Anything，`@huggingface/transformers` from jsdelivr）。
- 發布：GitHub Pages（Source＝`main` / root）。推上去 1–2 分鐘後更新。
- 本機輔助：幾支 Windows `.bat`（見第 5 章）。`.bat` 必須純 ASCII、不要用括號區塊、用 `goto`/label——中文＋全形括號會被 cmd 系統編碼吃掉引號導致指令被拆。

## 3. 目錄結構

根目錄檔案：
- `index.html` — 總覽首頁（卡片牆，分類分區＋即時搜尋）。
- `README.md` — GitHub 首頁用的總覽與工具索引表。
- `SKILL.md` — 本交接手冊（**不推上版控**，見第 12 章）。
- `list.txt` — 待整理連結收件匣；`list.txt.bak` — 舊備份。
- `.gitignore`、`push.bat`（一鍵推送）、`install-img2threejs.bat`、`start-img2threejs-workspace.bat`、`open-photo-to-3d.bat`。

子資料夾（每個一個工具，內含 `README.md`＋`index.html`；共 38 個），依首頁分類分組：

- **原創小工具（本人做的，可直接玩）**：`photo-to-3d`（照片→可旋轉 3D，可匯出 .obj）、`euphorbia-3d`（照片重建的程序化多肉）、`ascii-ocean`（純字元水下場景）、`pixel-koi`（像素錦鯉動態桌布）。
- **前端 UI / 動效元件**：`21st-dev`、`amicro`、`animata`、`icon-animator`、`feralui-gradients`、`thinking-orbs`、`scroll-world`、`vue-bits`、`aether-css`、`sticker-forge`、`mingcute-icons`。
- **AI × 3D / 創意網頁**：`blender-mcp`、`ghostpoly-ai`、`nature-web-threejs-gsap`、`paper-roll-threejs`、`higgsfield-mcp`、`aetherforge-pixel-ai`、`editorial-vision-studio`、`img2threejs`、`multi-agent-cad`。
- **AI Coding / Agent / Skills**：`codebase-memory-mcp`、`curated-codex-skills`、`mattpocock-skills`、`fable-method`、`taste-skill`、`claude-code-ios-simulator`、`poolside-laguna`、`runcat-neo`、`codex-web-to-video`。
- **建站 / 部署 / 資源**：`ai-studio-publish`、`ai-site-build-deploy`、`awesome-list`、`agavedex`。
- **未掛進首頁的資料夾**：`order-page`（純靜態購物車／貨到付款結帳測試頁，尚未接後台，未列入總覽；見第 6 章）。

> 這些子資料夾絕大多數是**外部工具的筆記頁**（介紹別人的 repo／服務），不是本專案自己的程式。只有「原創小工具」那組是自製可執行網頁。

## 4. 功能總覽

- **總覽首頁**：卡片牆，分類分區，依 `data-k` 關鍵字＋內文即時搜尋，空區自動隱藏；原創小工具專區置頂。
- **每個工具頁**：頂部返回總覽連結＋標題＋分類 tag＋一句話；卡片式 section；互動類有可玩 demo，服務類用「圖片位＋開啟官網/GitHub 連結」（GitHub/Google/Threads 多禁 iframe，故不用 iframe）；底部「資料來源」（官網/GitHub＋貼文＋擷取日期）。
- **原創小工具**：真正的互動應用（3D 檢視、匯出 .obj/PNG、Canvas 動畫等）。

## 5. 如何在新環境跑起來

- 看網站：直接雙擊任一 `index.html` 以瀏覽器開啟即可（純靜態），或開線上版 `https://jzx0930.github.io/Functional-reading/`。
- 發布更新：雙擊根目錄 **`push.bat`**（`git add -A` → `commit` → `push`），或用 GitHub Desktop 手動推。
- `open-photo-to-3d.bat`：用預設瀏覽器開 `photo-to-3d/index.html`。
- `install-img2threejs.bat`：把外部 skill img2threejs clone 進 `~/.claude/skills/`（需 git、Python 3.10+）。
- `start-img2threejs-workspace.bat`：在 `~/Documents/GitHub/my-3d` 開 Claude Code 工作區。
- 不需要安裝任何套件或執行建置。

## 6. 未啟用／未使用的功能與資產

- `order-page/`：購物車＋貨到付款結帳頁，**尚未接後台**（送出只顯示訂單摘要預覽），也**未掛進首頁卡片牆**。屬實驗／暫存資產。
- `list.txt.bak`：舊版連結備份，僅留存用。
- `list.txt` 末端可能有被截斷／帶追蹤參數／重複的網址（整理時以 post ID 判重並清理）。

## 7. 不納入版控的內容與原因

- `SKILL.md`（本檔）：交接文件，不污染對外 repo（見第 12 章），已列入 `.gitignore`。
- 其餘內容基本都要推（這就是要發布的網站）。目前 `.gitignore` 僅排除 `SKILL.md`。
- 注意：子資料夾 `img2threejs`、`multi-agent-cad` 等只是**筆記頁**，不含上游完整原始碼。

## 8. 機密與外部相依

- 本專案**不含任何金鑰或機密檔**（純靜態網站）。
- 外部相依（執行期由瀏覽器抓 CDN）：Three.js（cdnjs）、`@huggingface/transformers`（jsdelivr，photo-to-3d 用）。
- 發布相依：GitHub 帳號（`jzx0930`）＋ GitHub Pages。

## 9. 慣例與雷區

- 語言：中文為主，指令／程式碼保留原文；資料夾用工具原名（kebab-case），檔名小寫。
- README 最上方那行必須是「開啟 HTML」的 **Pages 絕對網址**（相對路徑在 github.com 只會顯示原始碼，不會渲染）。
- 讀 Threads 貼文：純 JS 渲染，`web_fetch` 會空白，**必須用瀏覽器工具**（Claude in Chrome：`tabs_context` → `navigate` → `get_page_text`）。**務必讀留言區**（常有安裝指令、官方步驟、反面觀點、相關工具、demo）。
- `.bat` 一律純 ASCII、用 `goto`/label，不要中文＋全形括號。
- 在沙箱環境**無法**代為 push（沒有使用者 GitHub 憑證、沙箱對 GitHub 網路被擋 403），也無法用 `file://` 開本機檔——要驗證頁面就用視覺化 widget 即時渲染給使用者看。

## 10. 當前狀態

- 規模：約 84 個檔案、38 個工具子資料夾。
- 近期新增：`aether-css`、`aetherforge-pixel-ai`、`agavedex`、`ascii-ocean`、`codex-web-to-video`、`editorial-vision-studio`、`icon-animator`、`mingcute-icons`、`multi-agent-cad`、`order-page`、`pixel-koi`、`sticker-forge` 等（原 SKILL.md 的 2026-07-23 清單已過時，本檔已更正）。
- 待辦／注意：`order-page` 未掛首頁且未接後台；`list.txt` 尾端有未整理連結。

## 11. 推庫策略（只推必要）

- 要推：首頁、各工具 `index.html`／`README.md`、`list.txt`、`.bat`、`.gitignore`。
- 不推：`SKILL.md`。
- 流程：改本機來源檔 → `push.bat` 或 GitHub Desktop → Pages 1–2 分鐘後更新。首次需在 GitHub → Settings → Pages → Source 選 `main` / root 存一次。

## 12. SKILL.md 不要推

本檔是跨裝置／跨 AI 的交接文件，只在本機與各裝置間同步，**不要推上 GitHub**（避免污染對外網站 repo）。已加入 `.gitignore` 的 `SKILL.md`。若換裝置，單獨複製本檔即可。

## 13. API / 外部網站：帳號與內容

- GitHub 帳號 `jzx0930`（repo `Functional-reading`、GitHub Pages 發布者）。
- 無需任何 API 金鑰。外部資源皆為公開 CDN（Three.js、HuggingFace transformers）。
- 各工具頁所介紹的外部服務（Higgsfield、FeralUI、21st.dev、DashScope/Gemini 等）屬「被介紹對象」，本專案本身不呼叫其 API。

---

## 維護規則

- 每次改動（新增工具、改首頁、改流程）後，回來更新第 3／4／10 章與日期。
- 數字、路徑、分類以實檔為準；發現本檔與實檔不符，先更正本檔再繼續。
- 保持「只讀這一份就能接手」——新資訊寫進對應章節，不要另開文件。

## 建議 commit 訊息（供推送非 SKILL 變更時參考）

```
Summary: docs: refresh project handoff notes and overview
Description:
- 更新工具清單與分類（新增 aether-css、ascii-ocean、pixel-koi、multi-agent-cad 等）
- 標註 order-page 為未掛首頁的實驗頁
- 整理 list.txt 待處理連結
（註：SKILL.md 本身已 gitignore，不會進此 commit）
```
