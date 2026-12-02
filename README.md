# 機場接送預約管理 MVP

一個使用 NocoBase、n8n 與 PostgreSQL 建立的模擬接案作品，
用於練習機場接送預約管理與自動通知。

## 功能

- 乘客透過公開表單填寫送機或接機預約。
- 管理員在後台查看預約清單、更新狀態及手動填寫司機資料。
- 新預約建立後，由 n8n 整理資料並透過 LINE 通知業者。

## 使用技術

- NocoBase 2.1.31：預約表單與管理後台
- n8n 2.20.7：自動化流程與 LINE 通知
- PostgreSQL 16：資料儲存
- Docker Compose：本機服務環境

## 本機環境

1. 複製 `.env.example` 為 `.env`，填入自己的設定。
2. 執行 `docker compose up -d`。
3. 使用以下本機網址：
   - NocoBase：http://localhost:13005
   - n8n：http://localhost:5686

> 注意：目前 Compose 只負責啟動服務。
> NocoBase 資料表、頁面、公開表單與工作流程，
> 以及 n8n 工作流程和憑證，尚須另外設定或匯入。
> LINE 通知也需要自行設定 LINE Messaging API 憑證。

## 目前狀態

已使用虛構資料測試公開表單、後台狀態更新、
手動填寫司機資料與 LINE 新預約通知。

第一版已完成本機功能測試，並提供 n8n 工作流程範例與 NocoBase 設定說明。

已測試四種預約狀態，並驗證 NocoBase 容器重建後，
既有預約資料與新預約 LINE 通知仍可使用。

尚未在全新環境依文件完成完整重建驗證。

## NocoBase 資料表

預約資料表的欄位與選項，請參考
[資料表說明](docs/nocobase-schema.md)。

## n8n 工作流程

範例檔案：`n8n/workflows/new-booking-line-notification.json`

匯入後需要：

1. 在 Webhook 節點重新設定 Header Auth 憑證。
2. 在 Postgres 節點重新設定資料庫連線憑證。
3. 在 HTTP Request 節點重新設定 LINE Bearer Auth 憑證，
   並將 `YOUR_LINE_USER_ID` 替換為自己的 LINE 收件者 ID。
4. 配置 NocoBase 預約資料表及新增紀錄觸發流程，
   並將預約 ID 傳送至 n8n Webhook。

請先使用測試資料驗證，再發布工作流程。