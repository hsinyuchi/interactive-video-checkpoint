---
name: sylvia-video-checkpoint
description: 【別名 / 別稱 (Aliases): sylvia-video-hub, hsinyuchi-video-checkpoint】打造高中職與全學科適用之「防快轉 YouTube 影片分段自學檢核互動網頁」(Interactive Video Hub & All-in-One Checkpoint Lesson, v2.2.0)。支援 5–20 題動態伸縮引擎、10 種可計分點選／寬容填空互動題型（是非／單格點選填空／單選／複選／點選排序／點選配對／分類歸納／多格詞庫填空／找碴找證據／寬容打字填空＋選配反思與可選 +5 反思加分）與方案 A 純客觀題 100 分制正式成績；以 S-B1L7（CEFR A1–A2）、S-B1L8（CEFR A2–B1）、S-B3L1（48 分鐘重補修 20+1 題 A1–A2）與 V-B5L6（技高 A2–B1）為黃金單檔母板，整合：(1) 開工環境自動健檢與無字幕影片本機 faster-whisper + PyAV 轉錄支援；(2) Step 2 強制跳出向老師確認題型與設計規範；(3) 4 道重補修考場防作弊鎖（獎狀與後台標註提交時間＋作答次數＋實際觀影時長、離開分頁自動暫停、選項亂序洗牌、題庫 Base64 編碼＋SHA-256 教師密碼＋學生連結自動隱藏試跳鈕）；(4) 獎狀級 100 分制 PNG 成績圖卡（5 組分數級距英文鼓勵台詞、先預覽確認再自選資料夾另存）；(5) 教師密碼導學儀表板與三階雲端策略（第 1 階免設定獎狀圖卡／第 2 階 📊 萬用 GAS 試算表研習教學首選／第 3 階選配 ⚡ 一鍵開房間免 GAS）。當老師要求製作 YouTube 防快轉分段檢核影片網頁、互動影音館新課、或提供研習指引時觸發。
---

# 🎬 Sylvia's Interactive Video Checkpoint Skill (`sylvia-video-checkpoint` v2.2.0)

本技能同時相容 **AI Agent（Antigravity / Codex / Claude Code / Gemini CLI）** 與 **網頁版 Gemini Skills（ZIP 直接上傳）**，協助各科教師將任意公開 YouTube 教學影片，快速轉換為**免帳號即用、支援 10 種自動計分互動題型、4 道重補修考場防作弊鎖、獎狀級 100 分制 PNG 成績圖卡，並支援「📊 萬用 GAS 試算表」與「⚡ 一鍵開房間（免 GAS）」雙軌切換**的「單一 HTML5 All-in-One 影片分段自學檢核網頁」。

---

## 📦 隨附黃金資產（v2.2.0 完全自包含於本技能目錄，跨電腦零依賴）

- `templates/golden_lesson_s-b1l7.html`：v2.2 黃金母板 A（**普高 CEFR A1–A2 友善版**）
- `templates/golden_lesson_s-b1l8.html`：v2.2 黃金母板 B（**普高 CEFR A2–B1 核心版**）
- `templates/golden_lesson_s-b3l1.html`：v2.2 黃金母板 C（**普高 48 分鐘重補修 20+1 題 A1–A2 友善版**，含反思自動加分 `+5` 與 9 種題型綜合示範）
- `templates/golden_lesson_v-b5l6.html`：v2.2 黃金母板 D（**技高 CEFR A2–B1 核心版**，含翠綠 `V-` 標籤與複選示範）
- `templates/golden_hub_index.html`：獨立《互動影音館》總覽首頁母板（支援普高 `S`／技高 `V` 篩選、CEFR 篩選、防斷行卡片底列與跨頻道通用著作權聲明；嚴守 No-Portal-Leak）
- `references/web_ai_prompt_route2.md`：**無 Agent 教師專用指南**（含 Gemini Skills ZIP 安裝法、網頁版 AI 提示詞與免指令上架步驟）

---

## 🔧 Step 0｜開工環境自動健檢與友善安裝引導（Preflight Check）

> **致所有執行的 AI Agent**：收到老師的新課需求時，**先靜默檢查本機環境**，切勿直接報錯當機！所有本機工具皆有「免安裝備案」，確保任何乾淨電腦（Windows／Mac）都能 100% 順利產出成品。

1. **檢查順序**：
   - `yt-dlp --version`（自動抓 YouTube 影片總秒數與精準時間軸字幕）
   - `python --version` 或 `python3 --version`（用於精準切片替換母板，防手滑改壞程式）
   - `node --version`（用於 `node --check` 1 秒語法品管驗收）
2. **若偵測到缺少 `yt-dlp`**：溫和提供二選一（絕不未經同意私自安裝）：
   - **選項 A**：取得同意後安裝 `winget install yt-dlp.yt-dlp`（Win）或 `brew install yt-dlp`（Mac）。
   - **選項 B**：打開 YouTube 影片下方「更多 → 顯示逐字稿（含時間戳記）」複製貼上即可繼續。
3. **若影片完全沒有字幕／逐字稿**：請老師貼至 **Google Gemini 網頁版**或 **NotebookLM** 產出「分段重點＋大約 `MM:SS` 時間點」再貼回製作。

---

## 🛡️ 核心鐵律（跨 Agent 防漂移規範，嚴禁違反）

1. **換肉不換骨（Strict Template Slicing）**：
   - **嚴禁從零手寫 HTML／CSS／JS**！必須以 `templates/golden_lesson_*.html` 為基底，只替換頁面課名／版權文字與 `const LESSON = {...};`。
   - **嚴禁改動或刪減既有 v2.1 引擎**：防快轉監控、YouTube IFrame API、倍速播放（`0.75x~1.5x`）、`exitFullscreenSafe()`、10 種自動計分互動題型渲染與判分、獎狀級 PNG 圖卡（`#rep-certificate-banner`＋三層存圖）、教師密碼鎖（`TEACHER_PASSWORD = 'teacher'`）、雙軌雲端派發（`⚡ 一鍵開房間 ?room=` ＋ `📊 萬用 GAS ?gas=`）與 JSONP 備援。
2. **製作前強制跳出確認設計（Mandatory Step 2 Gate）**：
   - **不論短片或長片，在寫入 HTML 之前一律必須先列出「每題暫停時間點、選用題型、題目大綱與計分方式」**，明確詢問老師：「**這樣的題型搭配與設計好不好？需要增減或更換題型嗎？**」待老師確認後再產出完整網頁。
3. **5–20 題動態彈性 ＋ 10 種可計分點選／寬容填空題型（方案 A 100 分制）**：
   - **建議題數**：2–5 分鐘短片 5–6 題；6–15 分鐘中片 7–12 題；15–60 分鐘長片 12–20 題（上限 20 題）。
   - **10 種可計分客觀題型（全支援手機單指友善互動，均計入 100 分制 `Math.round(初次答對題數 / 客觀總題數 * 100)`）**：
     1. `tf`：是非判斷 True / False（`options`: `"T"`、`"F"`）
     2. `cloze`：單格點選填空 Tap-to-Fill（題幹含 `________`，4 選項 A/B/C/D）
     3. `mc`：單選理解／推論 Multiple Choice（4 選項 A/B/C/D）
     4. `multi`：複選題 Multiple Select（`answer`: `"A,C"` 或 `["A","C"]`，全對給分；建議題幹標註 `(Choose TWO correct answers)`）
     5. `order`：點選排序題 Tap-to-Order（`items: [{key, text}, ...]`，`answer: "B,A,D,C"`；手機依序點擊蓋上 ①②③④，杜絕觸控拖曳卡頓）
     6. `match`：左右點選配對題 Tap-to-Match（`left: [{key, text}]`, `right: [{key, text}]`, `answer: {"1":"B","2":"A","3":"C"}`；點左再點右自動同色配對）
     7. `classify`：點選分類歸納題 Tap-to-Classify（`categories: [{key, label}]`, `items: [{key, text}]`, `answer: {"1":"P","2":"C"}`；點卡片再點分類箱）
     8. `wordbank`：多格詞庫點選填空 Multi-Blank Word Bank（題幹含 2–3 個 `________`，`options: [{key, text}]`, `answer: "B,A"`）
     9. `spot`：找碴／找證據句 Tap the Evidence / Error（`items: [{key, text}]`, `answer: "3"`）
     10. `fill`：寬容打字填空 Forgiving Fill-in-the-Blank（題幹含 `________`，`answer: ["burden", "a burden"]` 或 `"burden"`；**大小寫全給對、自動濾除頭尾多餘空白**，提示學生切記不要多打空白，重點在檢核找到正確關鍵字而非刁難輸入法）
   - **選配生活反思題型 (`open`) 與可選加分機制**：放最後一題，含 `strategyChoices` `S1/S2/S3`；預設不計分不扣分，若於 `LESSON` 設定 `"openBonusPoints": 5`（適合重補修激勵），學生完成反思後總分自動加 5 分（上限 100 分）並清楚標註於成績圖卡。
6. **4 道重補修考場防作弊鎖（v2.2 內建，搭配現場限時與巡堂效果最佳）**：
   - **① 作答次數與實際觀影時長紀錄**：獎狀圖卡與後台紀錄同步印出「提交時間（`YYYY-MM-DD HH:mm`）」、「第 N 次作答（`attemptCount`）」與「實際觀影耗時（`watchDuration`）」，一眼辨識真看或洗分。
   - **② 嚴格防快轉彈回鎖（`maxWatchedTime` ＋ `disablekb: 1`）＋ 離開分頁自動暫停**：追蹤學生實際觀看的最遠秒數，一旦往前偷拉 YouTube 進度條超過 2.5 秒即強制彈回原進度且**不彈出題卡**（往回拉重看放行；同時禁用鍵盤快轉鍵）；並監聽 `visibilitychange`，切換分頁立即自動暫停影片，杜絕快轉偷題與背景掛機。
   - **③ 選項順序隨機洗牌**：`cloze`、`mc`、`multi`、`order`、`match`、`classify`、`wordbank` 選項自動亂數重排，杜絕同學互傳 `1.A 2.C` 代號。
   - **④ 學生考場保護**：`LESSON` 題庫以 Base64 編碼載入（防 F12 隨手搜 `"answer"`）；教師密碼改用 SHA-256 雜湊比對（預設仍為 `teacher`，絕不寫明文）；學生經由 `?gas=` 或 `?room=` 派發連結進入時自動隱藏「🔒 試跳題卡」按鈕。
7. **教師備課一鍵列印總表、頁尾切齊與精煉 2 行通用著作權**：
   - 教師密碼解鎖「🎯 試跳題卡」選單後，內建 **`🖨️ 列印題目與詳解`**（自動依全部 10 種題型與反思題展開時間點、題目、完整選項、紅字標準答案、中文詳解與核心字彙，另開 A4 預覽頁供紙本列印或存 PDF 備課）；試跳選單強制維持 `max-h-[88vh] flex flex-col` 與中間清單 `overflow-y-auto flex-1 min-h-0`，確保 20 題以上長片上下按鈕永不被裁切；**所有列印樣式（主頁報告與題目詳解表）皆必須宣告 `@page { size: A4 portrait; margin: 14mm 15mm; }` 與 `thead { display: table-header-group; }`，嚴禁無邊界貼邊裁切**。
   - **英文科 vs 中文／跨科自動切換（`LESSON.lang`）**：英文科預設 `"lang": "en"`（保留美語朗讀與「核心字彙提示」）；**中文影片或中文授課科目一律設 `"lang": "zh"`，前端自動隱藏題卡與選項上的美語朗讀 `🔊` 按鈕，並自動改顯示「核心概念提示」**。
   - 普高 `S-B#L#`（深藍標籤）、技高 `V-B#L#`（翠綠標籤）、主題英語 `T-*`、他科 `HIST-01` 等；學生頁絕不外洩 Portal 連結；頁尾容器與主內容同寬（`max-w-5xl`），採**精煉 2 行 4 大法律護盾通用著作權聲明**（非營利教育示範、官方 IFrame API 合法內嵌未下載儲存、原權利歸屬、即時通知下架窗口）。
   - `#report-capture-card` 內建 `#rep-certificate-banner`，依 100 分制分數採 **5 組級距**（`90–100` 🥇 Gold Distinction／`80–89` 🌟 Excellent Work／`70–79` 🥈 Solid Achiever／`60–69` 🥉 Steady Explorer／`未滿 60` 🌱 Keep Growing）自動顯示對應榮譽徽章與英文鼓勵性台詞。
   - 點擊「🏆 預覽並下載獎狀圖卡 (PNG)」後，**先直接跳出高清預覽彈窗（預覽圖置頂）**，讓學生看過確認無誤，再點擊「💾 另存新檔（自選電腦資料夾）」（`showSaveFilePicker`）自由選擇存檔資料夾，或於手機使用原生分享存相簿／長按存圖。
5. **三階雲端派發與教學分流（研習教學優先 × 進階選配對比）**：
   - **第 1 階（零門檻預設）**：免任何後端設定，學生預覽並下載 100 分制 5 級英文獎狀 PNG 繳交作業。
   - **第 2 階（`📊 萬用 GAS 試算表`・研習教學首選／預設分頁）**：維持 `DEFAULT_GAS_URL = ''`，只需 Google 帳號即可獨立架設，透過 `?gas=` 多租戶連結將全班成績永久歸檔至個人試算表（相容 CARE Universal GAS 2.0 與內建 GAS 2.1）。
   - **第 3 階（`⚡ 一鍵開房間` 免 GAS・進階選配）**：適合已具備 AI Agent 與 Cloudflare Workers 帳號的教師進階研究（在技能中為**選配功能**；在 Sylvia 互動影音館網站上與第 2 階並列為互斥切換分頁，供研習現場即時對比示範）。內建 `DEFAULT_ROOM_API = ''`，一鍵建立 6 碼房間並產出 `?room=XXXXXX` 派發連結（30 天自動清除），且與 GAS 互斥不衝突。
6. **雙軌代碼隔離與學生介面純淨**：
   - 普高 `S-B#L#`（深藍標籤）、技高 `V-B#L#`（翠綠標籤）、主題英語 `T-*`、他科 `HIST-01` 等；英文科題幹純英文、作答後解鎖中文詳解；學生頁絕不外洩 Portal 連結，頁尾保留完整非營利著作權與下架聯絡聲明。

---

## 🔄 標準執行流程（4 步驟）

1. **Step 1｜環境健檢 & 抓真實時間軸**：確認影片 ID、總秒數、學制／科目代碼、CEFR 難度；用 `yt-dlp` 抓字幕或請老師貼時間軸逐字稿。
2. **Step 2｜規劃確認（強制先問再做）**：列出各檢核點時間、選用題型（可自由混搭 10 種計分題型＋反思）、題目大綱與配分，明確詢問老師「這樣的設計好不好？」，確認後才動工。
3. **Step 3｜切片產出 HTML & 更新總覽頁**：以 v2.1 黃金母板精準替換課名文字與 `const LESSON = {...};`；同步更新互動影音館 `index.html`、`dist/` 與 `README`。
4. **Step 4｜QA 驗收 & 多平台任選上架**：
   - 語法驗收：抽出所有 inline `<script>` 執行 `node --check` 確認 exit code `0`。
   - 結構驗收：確認無舊課殘留文字、包含 `rep-certificate-banner`、`DEFAULT_ROOM_API`、`report-preview-modal`、`GRADED_CPS`、`buildStudentDispatchUrl`。
   - 上架三選一：Cloudflare Pages（`hsinyuchi-video-hub`, `--branch=main`）／Netlify Drop／GitHub Pages；產出後自動在瀏覽器開啟驗收。
