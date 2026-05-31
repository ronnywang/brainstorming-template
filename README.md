# Brainstorming Template

一套用 AI 累積思考、孵化行動的知識管理系統。

**作者**：王向榮 Ronny Wang（[@ronnywang](https://github.com/ronnywang)）

---

## 這是什麼？

不是 AI chat app，是一套**結構化知識系統 × AI 助手**的組合：

- 每一個議題或專案都有獨立資料夾
- 對話原文逐字保存（不讓 AI 摘要，避免語意偏移）
- 洞察蒸餾成 `insights.md`，作為下次對話的 context 入口
- 有治理規範（憲法 + 法律）讓 AI 知道怎麼運作

結果是：每次開新對話，AI 能迅速站在上一次思考的肩膀上——不再從零開始。

👉 **[8 分鐘介紹簡報](https://ronnywang.github.io/brainstorming-template/)（g0v hackathon 2026-05-31）**

---

## 目錄結構

```
憲法.md                    # 全域規範（最高位階）
法律/
  分類-議題思辨.md           # 議題思辨類共同規定
  分類-專案.md              # 專案類共同規定
topics/
  {topic-id}/
    README.md              # 議題概覽、討論重點、待解問題
    insights.md            # 蒸餾後的洞察（恢復 context 的入口）
    conversations/
      YYYY-MM.md           # 對話逐字原文（按月分檔）
    references/            # 參考資料與來源文件
```

---

## 範例 Topics

本 repo 包含兩個真實使用案例：

### 📰 [media-literacy](topics/media-literacy/) — 媒體素養與新聞環境

**分類：議題思辨**

分析台灣網路新聞的系統性問題：
- 「挨轟新聞」的操作模式解剖
- 劣質媒體操作如何傷害它聲稱支持的進步議題
- 負責任的媒體應該怎麼做、結構性原因為何難以實現
- 「男性凝視」「文化挪用」等概念的精準定義與誤用辨析

---

### 🐾 [policy-animal-medical](topics/policy-animal-medical/) — 動物用人藥政策

**分類：議題思辨**

針對台灣「人用藥品用於犬貓及非經濟動物之使用管理辦法」的政策分析：
- 現行藥局中介模式的問題（藥師公會利益 vs 動物醫療實際需求）
- 替代方案架構（獸醫直接取得 + 登錄平台）
- 成果：[公開政策說明網頁](https://ronnywang.github.io/policy-animal-medical/)

---

## 如何複製使用

### 最小可行版（5 分鐘開始）

1. Fork 這個 repo，或直接複製目錄結構
2. 在你使用的 AI IDE（Claude Code、Cursor 等）中，把 `憲法.md` 設為 system prompt 或放在 `CLAUDE.md`
3. 新增你的第一個 topic：
   ```
   topics/my-first-topic/
     README.md
     insights.md
     conversations/
   ```
4. 開始對話，記得每次結束後更新 `insights.md`

### 核心三原則

| 原則 | 作法 | 為什麼 |
|------|------|--------|
| **conversations 逐字保存** | 從 session JSONL 直接抓取，不讓 AI 摘要 | 避免語意在摘要中偏移 |
| **references 留來源** | 公文、研究、外部資料原文存檔 | 倡議引用時可追溯 |
| **insights 蒸餾精華** | 每次對話後更新，標記日期 | 下次對話不必重建 context |

### 關於憲法修正

憲法裡有修憲程序規定：你可以直接跟 AI 說「我要修憲」，或 AI 提出建議後你確認才執行。這樣能避免 AI 自行改動規則。

---

## 技術細節

- 純 Markdown 文件，不依賴任何特定工具
- 適用於任何支援讀取 context 文件的 AI IDE（Claude Code、Cursor 等）
- 對話原文保存位置：`~/.claude/projects/` 內的 `.jsonl` 檔（Claude Code 專用）
- 版本控制建議：git，讓每次修憲、新增洞察都有記錄

---

## 授權

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本作品以 **CC0 1.0 Universal** 公開釋出至公共領域。

你可以自由複製、修改、散布、演出本作品，甚至用於商業目的，無需取得許可。
