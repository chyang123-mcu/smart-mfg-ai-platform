# smart-mfg-ai-platform

智慧製造中小企業 AI 應用平台原型（研究用骨架，尚無功能程式）。

本研究模型與 TIP、TESG 之評鑑無隸屬關係。

## 架構
- 構面：永續製程、技術整合、供應鏈協作、財務永續
- 方法：DEMATEL → ANP → VIKOR → ZOGP
- 資源與目標：(1) ABC 預算成本 (2) 導入時數 (3) AI 耗能上限 (4) 流程改善率
- 候選方案：AI 生產排程、設備預測分析、數位雙生製程、聯盟產業共生、碳資訊流分析

## 模組
| 目錄 | 功能 |
|---|---|
| modules/data-governance | 資料治理 |
| modules/model-tuning | 訓練調校 |
| modules/simulation | 設計模擬 |
| modules/validation | 測試驗證 |
| modules/deployment | 部署管理 |
| modules/monitoring | 成效追蹤 |

## 資料規則
企業原始資料、專家填答、金鑰與密碼不得提交。`data/sample/` 僅放模擬或去識別化資料。
