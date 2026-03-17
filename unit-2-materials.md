---
title: "單元二：實戰工作坊！打造你的第一個 AI 自動化助理"
author: "Jason"
date: "2026-03-14"
---

# 單元二：實戰工作坊！打造你的第一個 AI 自動化助理

理論說了這麼多，是不是手癢了？別急，這一個單元，我們要來點真格的！你將親手打造一個實用的 AI 自動化助理，讓他成為你處理「每日 AI 新聞」的得力幫手。

## 我們的目標

我們要打造一個「AI 新聞晨報小助理」。這個助理每天會自動完成以下任務：

1.  **自動搜尋**：每天定時搜尋關於 AI 的最新、最重要的幾則新聞。
2.  **內容總結**：運用 AI 的能力，將搜尋到的新聞內容整理成精簡的摘要。
3.  **圖片生成**：根據新聞主題，自動生成一張吸引人的封面圖。
4.  **發布報告**：將整理好的新聞摘要和圖片，自動發布到指定的平台（例如，一個 Markdown 檔案或 Telegram 頻道）。

聽起來是不是很酷？別擔心，我們會一步一步帶你完成！

## Step 1: 建立技能 (Skill) 骨架

首先，我們需要為這個新功能建立一個家。在你的 OpenClaw 工作區裡，找到 `skills` 資料夾，然後建立一個新的資料夾，就叫做 `ai-morning-report` 吧！

一個標準的 Skill 資料夾結構長這樣：
```
skills/
└── ai-morning-report/
    ├── SKILL.md         # 技能的說明書，告訴 AI 如何使用
    ├── scripts/         # 放置我們主要的執行腳本
    │   └── generate-daily.sh
    └── references/      # 存放一些參考資料或範本
        └── example-report.md
```

- `SKILL.md`: 這是最重要的檔案，它是你和 AI 之間的溝通橋樑。你要用清晰的語言在這裡寫下這個技能的用途、如何觸發、需要什麼參數等等。
- `scripts/`: 所有主要的自動化腳本都放在這裡。
- `references/`: 存放一些不會被執行的靜態檔案，像是報告的模板。

**Action:** 請依照上面的結構，建立 `ai-morning-report` 資料夾與對應的檔案。

## Step 2: 編寫核心腳本 (`generate-daily.sh`)

這是我們整個自動化流程的心臟。我們會用 Shell 腳本來串起所有的步驟。

```bash
#!/bin/bash

# 腳本說明：AI 晨報生成腳本

# 1. 設定今天的日期
TODAY=$(date +%Y-%m-%d)
OUTPUT_DIR="output"
REPORT_FILE="$OUTPUT_DIR/ai-report-$TODAY.md"

# 2. 搜尋 AI 新聞 (這裡我們先用一個 placeholder)
echo "🔍 正在搜尋最新的 AI 新聞..."
# 在真實世界中，這裡會是一個呼叫 web_search 工具的指令
SEARCH_RESULTS="1. Gemini 2.5 發布，多模態能力再創新高。\n2. 中國發布『天馬』大型語言模型，號稱史上最強中文模型。"

# 3. 呼叫 AI 進行總結
echo "✍️ 正在請 AI 總結新聞..."
SUMMARY=$(sessions_spawn --model "gemini-3-flash" "請幫我將以下新聞內容，總結成一段 150 字的晨報：$SEARCH_RESULTS")

# 4. 呼叫 AI 生成圖片
echo "🎨 正在請 AI 生成封面圖..."
IMAGE_PROMPT="一張充滿未來感的 AI 新聞封面，要有科技藍和賽博龐克的感覺"
# 真實世界會呼叫圖片生成工具，並回傳圖片路徑
IMAGE_PATH="$OUTPUT_DIR/ai-report-cover-$TODAY.png"
touch $IMAGE_PATH # 這裡我們先建立一個假檔案

# 5. 產生報告檔案
echo "📄 正在產生報告檔案..."
echo "---" > $REPORT_FILE
echo "title: AI 每日晨報 - $TODAY" >> $REPORT_FILE
echo "cover_image: $IMAGE_PATH" >> $REPORT_FILE
echo "---" >> $REPORT_FILE
echo "" >> $REPORT_FILE
echo "# AI 每日晨報 - $TODAY" >> $REPORT_FILE
echo "" >> $REPORT_FILE
echo "![封面]($IMAGE_PATH)" >> $REPORT_FILE
echo "" >> $REPORT_FILE
echo "## 今日頭條摘要" >> $REPORT_FILE
echo "$SUMMARY" >> $REPORT_FILE

echo "✅ 報告產生完畢！存放於 $REPORT_FILE"

```

**Action:** 將上面的腳本內容儲存到 `scripts/generate-daily.sh` 檔案中。

> **註**：這個腳本是一個簡化版，它展示了整個流程的樣貌。在真實的應用中，你會用 OpenClaw 提供的 `web_search`、`image` 等工具來取代文字 placeholder。

## Step 3: 撰寫技能說明書 (`SKILL.md`)

現在，我們要來教 AI 如何使用我們剛剛寫好的腳本。

```markdown
# Skill: AI Morning Report

## Description

This skill generates a daily AI morning report. It searches for the latest AI news, summarizes the content using an LLM, generates a cover image, and compiles it all into a Markdown file.

## How to Use

To trigger this skill, you can say:
- "Generate the daily AI report."
- "幫我產生今天的 AI 晨報。"
- "Run the morning report workflow."

## Workflow

When triggered, the agent will execute the `skills/ai-morning-report/scripts/generate-daily.sh` script.

The script will:
1.  Search for the latest AI news.
2.  Use a subagent (Jimmy) to summarize the news.
3.  Use another subagent (Oliver) to generate a cover image.
4.  Create a new Markdown file in the `output/` directory with the summarized report and the image.

## Expected Outcome

A new Markdown file named `ai-report-YYYY-MM-DD.md` will be created in the `/output` directory.
```

**Action:** 將上面的說明書內容儲存到 `SKILL.md` 檔案中。

## Step 4: 執行與驗證

所有零件都準備好了，是時候啟動我們的 AI 助理了！

在你的 OpenClaw 介面中，對你的 AI 代理下達指令：

> **"幫我產生今天的 AI 晨報。"**

如果一切順利，你的 AI 代理會讀取 `SKILL.md`，理解你的指令，然後執行 `generate-daily.sh` 腳本。執行完畢後，你應該會在 `output` 資料夾看到一個全新的 Markdown 報告！

---

恭喜你！你已經成功打造了你的第一個 AI 自動化助理。雖然這是一個簡化版，但它已經完整地展示了 OpenClaw 的核心理念：**透過技能（Skills）賦予 AI 代理執行複雜、多步驟任務的能力**。

在下一個單元，我們將會探討更進階的主題，包括如何處理錯誤、如何讓你的技能更加彈性，以及如何將這些報告自動部署到網站上。準備好迎接挑戰了嗎？
