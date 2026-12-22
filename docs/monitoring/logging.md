# Logging

本章說明 SuperCarter 目前的日誌結構與用途。

## 日誌位置

依目前程式設定，日誌主要寫在：

```text
%USERPROFILE%\Documents\SuperCarter\logs
```

程式啟動時也會自動建立此資料夾。

## 日誌分類

依目前 `NLog.config`，主要日誌會分成以下類型：

- `Communication`
- `Error`
- `Performance`
- `General`
- `Operation`

這些分類會各自寫入不同子資料夾與檔案。

## Communication Log

Communication Log 主要記錄：

- 通訊協定
- 傳送方向
- 訊息內容
- 序列化後的 payload

這類記錄適合用來追蹤：

- 指令送出內容
- 收到的回應
- gRPC 或序列埠通訊狀態

## Error Log

Error Log 主要用來記錄：

- 例外訊息
- StackTrace
- 通訊或監控流程中的錯誤

當使用者回報程式異常時，這通常是第一個應該查看的地方。

## 重複例外與畫面執行緒錯誤（1.15.6 起）

- **同一個例外不再灌滿日誌**：畫面類的例外（例如版面配置錯誤）在程式攔截後，每次畫面重繪都可能再發生。現在同一個錯誤（型別＋訊息第一行＋發生位置）60 秒內只記一次完整內容（Fatal，訊息含「同一錯誤 60 秒內不再重複記錄完整內容」），之後只累計次數，時間到補一行 Warn「Dispatcher Exception 持續發生：前 60 秒又發生 N 次」。換成不同錯誤時會先補報上一個錯誤被省略的次數。重複的錯誤不再觸發存檔。
- **畫面清單在背景執行緒被修改**：WPF 的「ItemsControl 與其項目來源不一致」要到下一次版面配置才丟出，堆疊看不出是誰改的。硬體配置頁與 Script Studio 的畫面清單在背景執行緒被修改時，會在**修改當下**記一筆 Error「在非 UI 執行緒修改畫面繫結物件：…來源：{檔案:行號}」並附上當時的呼叫堆疊，再改由畫面執行緒執行，清單不會進入不一致狀態。同一來源 60 秒記一次。看到這筆請連同 log 回報給開發者。

## 通訊異常日誌（1.15.2 起）

監控測試每次執行都會在 CSV 旁邊建立一份**同檔名、副檔名 `.txt`** 的通訊異常日誌。沒有異常時只有表頭；CSV 換檔後，之後的異常寫進新檔名對應的 txt。

只記錄三種狀況：

- `TIMEOUT`：RX 未回應。
- `FORMAT_ERROR`：格式錯誤，說明以 `INCOMPLETE:`、`MISMATCH:`、`LENGTH_ERR:` 開頭。
- `NAK(0xEC)`：裝置回否定回應，說明附上收到的封包與錯誤碼的完整說明。

每一行的格式：

```text
時間 | 類型 | 裝置 | 流程位置 | 指令名稱 | TX | RX | 說明
```

SuperCarrier 自己的指令寫進該 SC 的日誌；SuperEcho、電源供應器等共用裝置寫進每一份日誌。對應的 CSV 欄位標記見 [CSV 輸出](csv-export.md)。

## Performance Log

Performance Log 用於記錄：

- 操作名稱
- 執行時間
- 是否成功

適合拿來追查：

- 某些操作是否明顯過慢
- 執行時間是否異常增加

## General Log

General Log 會記錄一般資訊與狀態訊息，例如：

- 啟動與關閉
- 流程切換
- 一般執行資訊

## Operation Log

Operation Log 側重操作面記錄，例如：

- 使用者執行了什麼操作
- 操作結果是否成功
- 操作附帶訊息

## 備援日誌

若正式 Logging 發生問題，程式中也保留了簡單備援寫法，可能落到：

```text
fallback.log
```

這通常代表正式 NLog 流程有異常。

## Serial Port 額外日誌

依目前 `SerialPortCommunicationHandler`，序列埠開啟後也會動態建立對應 log target。  
因此針對特定 COM Port 的問題，有時也可以從通訊相關日誌中找到線索。

## 建議查看順序

排查問題時，建議先看：

1. `Error`
2. `Communication`
3. `Operation`
4. `General`

如果是效能問題，再補看 `Performance`。
