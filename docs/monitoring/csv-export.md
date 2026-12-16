# CSV 輸出

本章說明 SuperCarter 目前監控資料與錯誤資料的 CSV 輸出行為。

## 輸出位置

依目前程式設定，監控輸出預設會寫入：

```text
%USERPROFILE%\Documents\SuperCarter\result
```

程式啟動時會自動建立此資料夾。

## 兩種主要輸出

目前可見的 CSV 輸出主要分成兩類：

- 監控量測資料
- 錯誤資料

## 監控量測資料

監控資料輸出由 `MonitordataOutputFormat` 負責，預設檔名格式類似：

```text
yyyyMMdd_HHmmss_<自訂名><裝置名>_Data.csv
```

資料內容會包含：

- 時間
- 主迴圈與 Block / Phase 資訊
- 溫度與濕度
- 外接電源值
- 目標 PowerMode / Pattern / Brightness
- 各組 Sample 的電壓、電流、Diagnostic、LightSensor、Touch 等欄位

## 錯誤資料

錯誤資料輸出由 `MonitorErrdataOutputFormat` 負責，預設檔名格式類似：

```text
yyyyMMdd_HHmmss_<自訂名><裝置名>_ErrData.csv
```

資料內容會包含：

- 時間
- Port 名稱
- Error type
- Loop / Block / Phase
- PowerMode
- 命令名稱
- 預期值
- 實際值
- Send command
- Receive command

## 異常標記（1.15.2 起）

監控量測資料裡，**某個項目有送出指令、但沒有拿到正確的數值**時，該欄位會寫入異常標記，而不是 `NA`。`NA` 只代表這一列沒有量這個項目。

收發流程：沒有回應或回應不完整時，程式會先多等 300 ms 把晚到的資料收完；仍然失敗才清空接收緩衝區、重送一次。重送後還是失敗，才寫入 `TIMEOUT` 或 `INCOMPLETE`。

| 標記 | 意義 |
| --- | --- |
| `DISCONNECTED` | 通道斷線，指令沒有送出 |
| `TIMEOUT` | 重送後兩次都沒有回應 |
| `INCOMPLETE` | 回應不完整（缺少結尾 `0D 0A`） |
| `NAK(描述)` | 裝置回否定回應（head byte `0xEC`），括號內是錯誤碼的簡短描述 |
| `MISMATCH` | 回應跟送出的指令對不上 |
| `LENGTH_ERR` | 回應長度與 DLC 不符 |
| `OUT_OF_RANGE` | 結構正確，但數值全是 `0xFF`（感測器無效值） |
| `TOUCH_NO_FRAME` / `TOUCH_CORRUPT` / `TOUCH_NO_FINGER` / `TOUCH_FINGER_MISMATCH` | 觸控整輪沒有 frame、frame 全部不完整、沒有手指、手指數超過預期 |

同一個欄位遇到多個標記時，保留表中較前面的；之後同一列若有正常數值，數值會蓋掉標記。

### NAK 錯誤碼

否定回應格式為 `EC [位址/功能] [功能/Tx] [錯誤碼] 0D 0A`，錯誤碼在第 4 個 byte，依《UCS for Stress & DVPV》規格：

| 裝置 | 錯誤碼 | CSV |
| --- | --- | --- |
| 共通 | `7F 7F 00` | `NAK(看門狗重啟)` |
| SuperCarrier | `0x00` | `NAK(連線中斷)` |
| SuperCarrier / SuperEcho | `0x01` | `NAK(未實作)` |
| SuperCarrier / SuperEcho | `0x02` | `NAK(格式錯誤)` |
| SuperCarrier | `0x11` | `NAK(I2C無ACK)` |
| SuperCarrier | `0x12` | `NAK(I2C卡死)` |
| SuperCarrier | `0x13` | `NAK(Rx資料異常)` |
| SuperCarrier | `0xF0` | `NAK(其他錯誤)` |
| SuperEcho | `0xF0` | `NAK(量測無回應)` |
| — | 表上沒有的碼 | `NAK(0x55)` 這類，直接寫錯誤碼 |

每一筆異常的完整說明（收到的封包、錯誤碼說明）記在「通訊異常日誌」，見 [Logging](logging.md)。

## 檔案分段

目前資料輸出有列數上限概念：

- 一般監控資料預設上限約 `50000` 筆
- 錯誤資料也有相似的分檔邏輯

當超過上限時，系統會建立新的 CSV 檔案繼續寫入。

## 使用者自訂名稱

輸出檔名可附帶：

- `UserDefinedName`
- `DeviceName`

因此若你在流程中有設定自訂標識，檔名會更容易對應到實際測試批次。

## 常見用途

CSV 輸出通常用於：

- 監控結果留存
- 後續資料分析
- 錯誤追查
- 匯入 Excel 或其他分析工具

## 常見問題

### 沒有看到 CSV 檔案

請先確認：

- 監控流程是否真的有開始
- 輸出資料夾是否存在
- 程式是否有寫入權限
- 執行過程中是否提早中止

### 檔案名稱不好辨識

若有批次或設備區分需求，建議在流程中使用明確的自訂名稱，讓輸出檔名更容易辨識。
