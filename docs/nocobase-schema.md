# NocoBase 資料表

## 預約紀錄（bookings）

使用 General collection，保留 NocoBase 預設的 ID、
建立時間、建立者、更新時間及更新者欄位。

| 顯示名稱 | 欄位名稱 | 欄位介面 | 說明 |
|---|---|---|---|
| 接送類型 | `transfer_type` | Single select | 必填；選項見下方 |
| 乘客姓名 | `passenger_name` | Single line text | 必填 |
| 聯絡電話 | `contact_phone` | Single line text | 必填 |
| 接送日期與時間 | `pickup_at` | Datetime (with time zone) | 必填；啟用 Show time |
| 機場名稱 | `airport_name` | Single line text | 必填 |
| 上車地點 | `pickup_location` | Single line text | 必填 |
| 下車地點 | `dropoff_location` | Single line text | 必填 |
| 乘車人數 | `passenger_count` | Integer | 必填 |
| 行李件數 | `luggage_count` | Integer | 必填；可填 0 |
| 航班編號 | `flight_number` | Single line text | 選填 |
| 備註 | `notes` | Long text | 選填 |
| 預約狀態 | `status` | Single select | 預設待處理 |
| 司機姓名 | `driver_name` | Single line text | 管理員填寫 |
| 司機電話 | `driver_phone` | Single line text | 管理員填寫 |

必填規則目前設定在管理員新增表單與公開表單中。

### 接送類型選項

| Option value | Option label |
|---|---|
| `dropoff` | 送機 |
| `pickup` | 接機 |

### 預約狀態選項

| Option value | Option label |
|---|---|
| `pending` | 待處理 |
| `confirmed` | 已確認 |
| `completed` | 已完成 |
| `cancelled` | 已取消 |

預設值為 `pending`。

## 新預約通知工作流程

在 NocoBase 建立以下工作流程：

- 名稱：新預約通知 n8n
- Trigger type：Collection event
- Collection：Main / 預約紀錄
- Execute mode：Asynchronously
- Trigger on：After record added

在觸發節點後加入 HTTP request：

- HTTP method：POST
- URL：`http://n8n:5678/webhook/airport-booking-created`
- Content-Type：application/json
- Header name：`x-webhook-secret`
- Header value：自行設定，需與 n8n Webhook 的 Header Auth 一致
- Body：

```json
{
  "booking_id": "{{$context.data.id}}"
}
```

## 管理員後台

建立 Modern page (v2)，名稱為「預約管理」。

加入 Table 區塊，資料來源選擇「預約紀錄」，顯示預約與司機欄位。

- 表格上方加入 Add new 操作。
- 新增表單加入乘客與行程的 11 個欄位。
- 將接送類型、姓名、電話、接送日期時間、機場、
  上車地點、下車地點、乘車人數與行李件數設為必填。
- 航班編號與備註維持選填。
- 加入 Submit 按鈕。
- 每筆紀錄加入 Edit 操作，使用 Form (Edit) → Current record。
- 編輯表單加入預約狀態、司機姓名、司機電話及 Submit 按鈕。

## 公開預約表單

啟用 Public forms 外掛，建立「機場接送預約表單」，
Collection 選擇「預約紀錄」，Type 選擇 Form。

加入與管理員新增表單相同的 11 個欄位、
九個必填規則及 Submit 按鈕。
不要加入預約狀態、司機姓名與司機電話。

成功提示設定為「預約資料已送出」，
並說明將由服務人員確認後聯繫。

使用 Open form 取得網址，再以無痕視窗驗證不需登入即可填寫。
本機網址僅供本機使用，對外展示需另外規劃部署。