# Interactive Video Checkpoint Skill (`sylvia-video-checkpoint` v2.2.0)

專為臺灣高中職與全學科教師打造的 **「防快轉 YouTube 影片分段自學檢核互動網頁」AI 技能包**。

只要提供任意公開 YouTube 教學影片連結（或時間軸逐字稿），即可由 AI Agent（Antigravity / Codex / Claude Code / Gemini CLI）或網頁版 Gemini 一鍵產出**單一自包含 HTML5 互動學習網頁**，免學生登入、跨載具響應式設計，進教室馬上能用！

---

## 核心特色

1. **5～20 題動態伸縮 × 10 種自動計分互動題型（100 分制）**
   - 支援：是非題、單格點選填空、單選題、複選題、點選排序、左右配對、分類歸納、多格詞庫填空、找碴／找證據句、寬容打字填空，以及選配生活反思題（可選 `+5` 加分）。
2. **4 道考場防作弊鎖**
   - 防快轉彈回鎖（往回重看放行、往前偷拉彈回）、切換分頁自動暫停、選項順序隨機洗牌、題庫 Base64 編碼與 SHA-256 教師密碼驗證。
3. **獎狀級 100 分制 PNG 成績圖卡**
   - 完成後自動生成 5 級距榮譽獎狀圖卡（標註提交時間、作答次數與實際觀影時長），支援先預覽再自選資料夾另存 PNG 或手機存相簿。
4. **雙軌零門檻收成績架構**
   - **第 1 階（免後端預設）**：學生直接下載 PNG 獎狀圖卡繳交作業。
   - **第 2 階（免費 Google 試算表 GAS）**：串接教師個人 Google 試算表，自動歸檔全班成績與作答明細。
   - **第 3 階（進階選配）**：支援自行部署 Cloudflare Workers 房間模式（本開源版已清除作者個人伺服器網址，請依需求自行設定）。
5. **跨科通用**
   - 英文科（`lang: "en"`）內建美語發音與核心字彙提示；中文／跨學科（`lang: "zh"`）自動隱藏英語朗讀鈕並切換為核心概念提示。

---

## 檔案結構

```text
interactive-video-checkpoint/
├── SKILL.md                              # 核心 AI 技能指令規範（v2.2.0）
├── references/
│   └── web_ai_prompt_route2.md           # 無 Agent 教師專用指南（網頁版 AI 適用）
└── templates/
    ├── golden_lesson_s-b1l7.html         # 黃金母板 A（普高 CEFR A1–A2）
    ├── golden_lesson_s-b1l8.html         # 黃金母板 B（普高 CEFR A2–B1）
    ├── golden_lesson_s-b3l1.html         # 黃金母板 C（48 分鐘重補修 20+1 題）
    ├── golden_lesson_v-b5l6.html         # 黃金母板 D（技高 CEFR A2–B1）
    └── golden_hub_index.html             # 獨立《互動影音館》總覽首頁母板
```

---

## 快速安裝與使用

### 方式一：AI Agent（Antigravity / Codex / Claude Code）
1. 下載本倉庫（點上方綠色 `Code` ➔ `Download ZIP`）並解壓縮。
2. 將整個資料夾放進你的 Agent 技能目錄（例如 `~/.gemini/config/skills/sylvia-video-checkpoint/` 或 `~/.codex/skills/sylvia-video-checkpoint/`）。
3. 在對話中提供 YouTube 影片連結並說：「請用 `sylvia-video-checkpoint` 幫我製作這支影片的防快轉分段檢核網頁」。

### 方式二：未使用本機 Agent 的老師
請直接參考 [`references/web_ai_prompt_route2.md`](references/web_ai_prompt_route2.md)，內附網頁版 Gemini 使用指南與免指令上架步驟。

---

## 授權聲明

本專案採 **CC BY-NC-SA 4.0（姓名標示－非商業性－相同方式分享）** 授權，歡迎各級學校教師免費於非營利教學中使用與改作。示範影片與課文素材著作權歸屬原權利人所有。
