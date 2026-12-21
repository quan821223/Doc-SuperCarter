# 硬體配置（Stage 1）

SuperCarter 1.15.5 起，主畫面左側導覽新增「硬體配置」頁（排在 CAN Gateway 之前）。測試前先在這裡偵測並鎖定硬體配置，Script Studio（Stage 2）與之後的執行（Stage 3）都以鎖定的配置為準。

## 偵測

按「偵測」後，程式列舉所有 COM 埠，依 USB 晶片判斷要送哪種識別指令，並行完成偵測（有進度條，可取消）：

| 裝置 | 識別方式 | 通道 |
|---|---|---|
| SuperCarrier #1～#3 | UCS `FA 52 00 1A 00`，回 `FA 01`～`FA 03` | USB 虛擬序列埠 |
| SuperEcho | 同上，回 `FA 10` | USB 虛擬序列埠 |
| Video Source | 同上，回 `FA 20` | USB 虛擬序列埠 |
| GW PSW 電源 | SCPI `*IDN?` | USB-CDC、TCP 2268 |
| Chroma 62000P 電源 | SCPI `*IDN?` | RS-232（9600 8N1）、TCP 2101 |

TCP 電源要先在裝置清單「新增 TCP」輸入 IP 與埠號。未鎖定時支援熱插拔：插上新裝置會自動偵測，拔除會從清單移除。

偵測完成後會讀出各裝置狀態：SuperCarrier 各 TX 與 Touch／ALS、SuperEcho 各 CH 的模組（Current／Feedback／Wakeup 等）與 SHT85 #1、#2。

## 配置規則與鎖定

配置頁依規則檢查（代碼 HC001～HC018），有錯誤時無法鎖定：

- **至少要有 1 台認得的裝置**。可以只接電源供應器（例如只為了控制電源）、只接 SuperEcho 或只接 SuperCarrier；缺 SuperCarrier 或 SuperEcho 只會提醒。SuperEcho 最多 1 台。
- SuperCarrier 編號可任意組合（例如 SC1＋SC3），但不可重複；多台 SC 的 Active TX 位置必須相同；TX 總數不超過 6。
- TX 依 SC 編號、TX 由小到大自動對應到 SuperEcho CH1～CH6。被對應的 CH 的 Current／Feedback／Wakeup 模組與 SHT85 #1 必須是 Active。
- TX 狀態為 NA 時，該 TX 的 Touch／ALS 一律為 OFF、不可修改。

**翻轉功能**：不是每個產品都有翻轉機構。SuperCarrier 卡片右上角的「翻轉功能」有勾選時，調試介面才顯示翻轉控制並讀取翻轉角度；沒勾時完全不送翻轉指令，Script Studio 也視為沒有翻轉功能。鎖定後不可修改。

**Script Studio（Stage 2）跟著鎖定的配置**：鎖定後 Script Studio 會自動改用這份配置。Pre-Condition 的溫濕度 #1／#2 與溫箱狀態取樣不能勾選，依 SHT85 是否 Active、有沒有 SuperEcho 自動決定；Hardware Requirements 不需手動確認，會直接顯示是否「與 Stage 1 同步」，缺少的硬體（例如腳本有 Flip Test 但沒勾翻轉功能）會標紅。

**手動調整 CH 對應**：SuperEcho 的「對應 TX」可用下拉選單改；選到已經在別的 CH 的 TX 時，兩個 CH 會對調。按「恢復自動對應」回到預設。

**人工覆寫**：FW 回報的狀態有時不正確（例如 SuperEcho 某 CH 明明有接卻回 NA）。在配置頁點狀態格即可強制設為 Active 或 NA，必須填寫原因。覆寫的格子以橘框顯示「偵測值→覆寫值」，並記錄在鎖定的配置中。

檢查沒有錯誤後按「確認並鎖定配置」。**鎖定後配置凍結**：不能偵測、新增或移除硬體，也不能改覆寫與 CH 對應。要變更請先解除鎖定。

## 連線異常

鎖定後，程式每 2 秒檢查一次各裝置的連線。COM 埠消失、TCP 被關閉或逾時（約 5 秒）時，畫面上方出現紅色「連線異常」橫幅，裝置清單與調試面板也會標示。裝置接回後，程式會重新識別，**必須是同一台裝置**才會自動恢復；換成別的裝置會維持連線異常。

## 調試介面

鎖定後才能使用。依序顯示 SuperEcho、SC1～SC3、電源、樹莓派，可開啟即時監看並查看通訊 Trace：

- **SuperEcho**：各 CH 電流／Feedback／Wakeup／光感／LED 讀值、SHT85、Chamber；馬達「轉一圈」、連續、停止；KL30 電源開關（`DA 57 00 {CH} 01/00`，切斷或恢復該路顯示器的電瓶供電）；LED。
- **SuperCarrier**：BIST 畫面、亮度、電源模式、翻轉角度（有勾翻轉功能時）與各項讀值。上方「全部 TX（整體）」可一次切換 Normal／Sleep／Standby／Power Off 與 BIST 畫面（`FA 57 00 02 01/00/03/02`；Power Off 為關閉 SuperCarrier 電流路徑上的 Power Switch，防止 Sleep 漏電流）。每個 TX 列的電源按鈕送 `FA 57 {TX} 02 xx`。
- **電源**：設定電壓／電流／OVP／OCP、輸出開關、清除保護、即時電壓電流。指令全部來自下方的 SCPI 方言。

調試介面的通訊都在背景執行，各裝置並行讀取，畫面不會因為等待裝置回應而卡住。狀態為 NA 的模組不會被查詢。

畫面寬度不足（例如小筆電）時，工具列、配置頁與調試介面會出現水平捲軸，不會擠掉欄位內容。

## 模擬裝置

沒有實機時，可在裝置清單加入模擬的 SuperCarrier、SuperEcho、Video Source 或電源，走完偵測、鎖定與調試的完整流程。模擬裝置有「斷線／接回」按鈕，可以測試連線異常。

## SCPI 電源方言

Stage 1 調試、Stage 2 Script Studio 與 Stage 3 執行共用同一份電源 SCPI 方言。內建 4 種：

- GW PSW Single（PSW 30-72 等單路機型）
- GW PSW-Multi（PSW-720 / PSW-1080）
- Chroma 62000P 系列
- IEEE 488.2 通用

**自訂方言**：方言檔放在 `{主程式目錄}\config\ScpiDialects\*.scpi.json`。第一次執行時，程式會把 4 種內建方言匯出成可編輯的範例，並附一份 README.txt。在 Script Studio 工具列的電源方言下拉選單旁：

- 「📂 SCPI」：開啟方言資料夾。滑鼠移到按鈕上，可看到資料夾路徑、目前方言來自檔案或內建，以及載入錯誤。
- 「⟳」：修改檔案後重新載入，Stage 1／2／3 同時生效，已連線的電源不需重連。

`dialectId` 和內建方言相同的檔案會取代內建版本；刪掉檔案就回到內建。新增型號時，用 `idnMatchPatterns`（正規表示式）比對 `*IDN?` 的回應。指令模板可用的佔位符號：`{V}` 電壓、`{I}` 電流、`{CH}` 通道。

**基本指令集**：每個方言都必須定義以下 8 項，缺任何一項，該檔案不會載入，並列出缺少的項目：

| 項目 | 欄位 |
|---|---|
| 設定電壓／電流 | `setVoltage`（要有 `{V}`）、`setCurrent`（要有 `{I}`） |
| 設定 OVP／OCP | `setOvp`（`{V}`）、`setOcp`（`{I}`） |
| 讀取電壓／電流 | `queryVoltage`、`queryCurrent`（必須是含 `?` 的查詢指令） |
| 輸出開關 | `outputOn`、`outputOff` |

另外 `applyAndPowerOn`、`powerOffAndZero` 是檔案格式必填（腳本的上電／關電）。`clearProtection`、`queryOutputState`、`queryOvp`、`queryOcp` 為選用，沒有定義時調試介面對應的按鈕顯示「方言未定義」。

!!! note
    Stage 1 已鎖定的電源沿用鎖定時的方言。為新型號新增方言檔後，要先解除鎖定再重新偵測。程式若裝在沒有寫入權限的資料夾（例如 Program Files），無法建立方言資料夾，只會使用內建方言。

## 設定檔位置

- 硬體配置（TCP 端點、模擬裝置、覆寫、CH 對應、熱插拔設定）：`%LocalAppData%\SuperCarter\Stage1\hardware-config.json`
- SCPI 方言：`{主程式目錄}\config\ScpiDialects\`
