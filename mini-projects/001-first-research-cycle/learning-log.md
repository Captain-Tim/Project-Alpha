# Mini Project 001 Learning Log

這份紀錄在每個 stage 結束時更新一次。它用來調整教學難度，並讓未來的自己或新的 AI session 能從正確的位置繼續。

它不是研究結果、正式 retrospective，或技能通過紀錄。

## Stage 0: Research question, rule, baseline, and hypothesis

**Date:** 2026-08-16  
**Status:** Complete

### Stage summary

- 能說明 Rule 與 Baseline 的交易方式。
- 知道訊號在當日收盤後形成，下一個交易日才執行，因此不能用下一個開盤價形成訊號。
- 能計算 gross return、扣除 0.10% 成本後的 net return，以及 mean daily net return。
- 知道 Rule 的現金日 return 應記為 0，才能和每天交易的 Baseline 做全期間比較。
- 完成可被結果推翻的 hypothesis：預測 Rule 在 2021–2025 final-test period 的 mean daily net intraday return 高於 Baseline。

### Learner feedback

- 整體內容偏簡單。
- 正式撰寫 hypothesis 是第一次做，仍有新的學習價值。
- 過程稍微冗長，但也像研究開始前的 kickoff，帶來一些必要的儀式感。

### Coach feedback

- Rule、Baseline、訊號時間與報酬計算的基本理解已建立。
- 能辨認 trade-day average 和 all-days average 回答不同問題，並能為公平比較選擇合適的分母。
- 一開始使用 `net return` 和「優於」時較籠統；經引導後，能把 hypothesis 收斂到明確的期間、指標與方向。
- 對 cash drag 與 compounding 的差別剛接觸，後續遇到 cumulative return 時需要再確認。
- 後續教學應減少簡單題目的預先示範，先讓 learner 自己推導；保留研究設計決策的理由與 checkpoint。

## Stage 1: Freeze the research plan

**Date:** 2026-08-16  
**Status:** Complete

### Stage summary

- 完成並凍結 `research-plan.md`，包含研究問題、hypothesis、Rule、Baseline、日期切分、0.10% 成本與結論規則。
- 確認 development period 為 2010–2020，final-test period 為 2021–2025，兩者不重疊，並依實際執行日歸類報酬。
- 選定 Twelve Data，使用 regular-session、unadjusted daily `Open` 與 `Close`，並記錄官方文件、使用條款及下載日期。
- 原始 CSV 已存入 `data/raw/` 且不納入 Git。初步驗證為 4,026 筆，涵蓋 2009-12-30 至 2025-12-31；完整資料稽核留到 Stage 2。
- 尚未建立 notebook，也尚未檢視 development 或 final-test 的研究結果。

### Learner feedback

- 資料下載過程幾乎由 AI 代理，因此不確定自己是否需要理解如何下載資料。
- 資料的初步驗證也由 AI 完成，因此不確定自己是否需要親自學習資料驗證。
- 本 stage 學到了 cumulative return，以及 development period 與 final-test period 的觀念。

### Coach feedback

- 能主動指出 mean daily return 無法取代複利後的 cumulative return，並能說明波動耗損可能使期末資金低於直覺預期。
- 已建立 development/final-test 分工與避免資料洩漏的基本概念。
- API key、PowerShell session 變數及資料供應商日期邊界仍需要透過實作累積熟悉度。
- 尚未接觸任何研究結果，因此 research plan 可以在此時凍結。
- Learner 不需要背誦 PowerShell 或 API 語法，但需要能說明資料來源、下載參數、raw-data 保存方式，以及如何重現取得流程。
- 資料驗證是本專案要練習的核心技能。AI 已做的初步檢查只算排錯，不算 learner 的 Stage 2 證據；Stage 2 應改由 learner 執行、解釋並記錄檢查，AI 只提供目的說明與 review。

## Current handoff

- Stage 1 complete. `research-plan.md` is frozen.
- 原始 SPY CSV 已下載，但 `data-audit.md` 尚未建立，Stage 2 尚未完成。
- Next action: 開始 Stage 2，由 learner 逐項執行與解釋 raw-data checks，先理解每項檢查要防止的問題，再建立 `data-audit.md`。
