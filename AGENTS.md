# AGENTS.md — Cozo Fitness Bar

## 網站概述

Cozo Fitness Bar 是台北信義區的健身酒吧館。本文件說明 AI agent 可代替用戶執行的動作，以及如何與本網站互動。

## AI Agent 可執行的動作

### 1. 查詢定價與會員方案
- 機器可讀定價：`https://www.cozofitness.com/pricing.md`
- 三種方案：STARTER（NT$1,200/月）、PRO（NT$2,200/月）、ELITE（NT$3,800/月）
- 首次體驗課程免費，無需綁約

### 2. 查詢課程資訊
- 可透過 `https://www.cozofitness.com/#classes` 瀏覽所有課程
- 或透過 `https://www.cozofitness.com/llms.txt` 取得結構化課程清單

### 3. 預約免費體驗課程
- 預約入口：`https://www.cozofitness.com/#cta-banner`
- 聯絡信箱：info@cozofitness.com
- 電話：02-2345-6789

### 4. 查詢營業時間與地點
- 地址：台北市信義區松仁路 100 號 2F
- 週一至週五：07:00–22:00
- 週六至週日：08:00–20:00

### 5. 瀏覽菜單
- 菜單頁面：`https://www.cozofitness.com/#menu`
- 含特調飲品、蛋白碗餐、季節限定套餐

## 限制說明

- 本網站目前為靜態網頁，無即時預約 API
- 付款須透過現場或人工接洽完成
- 課表如有異動，以官方 Instagram（@cozofitness_bar）公告為準

## 資料來源與更新頻率

| 資料 | 來源 | 更新頻率 |
|------|------|----------|
| 定價 | `/pricing.md` | 每季 |
| 品牌資訊 | `/llms.txt` | 每季 |
| 課程 | `/index.html#classes` | 每月 |
| 菜單 | `/index.html#menu` | 每月 |
