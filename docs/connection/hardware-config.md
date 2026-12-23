# 硬體配置（Stage 1）

SuperCarter 1.15.5 起，主畫面左側導覽新增「硬體配置」頁（排在 CAN Gateway 之前）。本頁內容更新到 1.15.6。測試前先在這裡偵測並鎖定硬體配置，Script Studio（Stage 2）與之後的執行（Stage 3）都以鎖定的配置為準。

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

**SuperEcho 模組狀態怎麼判斷**：每個模組用一道狀態查詢指令一次取回 CH1～CH6 的狀態，回應 `DA {模組} 08 [CH1..CH6] 0D 0A`，每個 byte 依協議定義為 `0x00` NA（未連接）、`0x01` Active、`0x02` Error。

| 模組 | 狀態查詢 | 調試介面讀值（另一道指令） |
|---|---|---|
| Current | `DA 52 04 00 00` | `DA 52 0C 00 {CH}` |
| Feedback V | `DA 52 05 00 00` | `DA 52 0D 01 {CH}` |
| Wakeup V | `DA 52 05 00 01` | `DA 52 0D 02 {CH}` |
| Light Sensor | `DA 52 09 00 00` | `DA 52 09 01 {CH}` |
| ALS LED | `DA 52 0A 00 00` | `DA 52 0A 01 {CH}` |
| Motor | `DA 52 03 00 00` | － |
| SHT85 #1、#2 | `DA 52 02 00 00` | `DA 52 02 01 {#}` |

配置頁顯示的 Active／NA 只看狀態查詢的結果；讀值指令只在調試介面使用。

## 配置規則與鎖定

配置頁依規則檢查（代碼 HC001～HC019），有錯誤時無法鎖定：

- **至少要有 1 台認得的裝置**。可以只接電源供應器（例如只為了控制電源）、只接 SuperEcho 或只接 SuperCarrier；缺 SuperCarrier 或 SuperEcho 只會提醒。SuperEcho 最多 1 台。
- SuperCarrier 編號可任意組合（例如 SC1＋SC3），但不可重複；多台 SC 的 Active TX 位置必須相同；TX 總數不超過 6。
- TX 依 SC 編號、TX 由小到大自動對應到 SuperEcho CH1～CH6。被對應的 CH 依模組分兩級檢查（沒有對應 TX 的 CH 不檢查）：

| 模組 | 不是 Active 時 | 代碼 | 原因 |
|---|---|---|---|
| Current、Feedback V、Wakeup V | 錯誤，不能鎖定 | HC009 | 必要模組：每個顯示器測試都會量電流與 KL30／Wakeup 電壓（協議文件的初始化規則：Active 模組數量須與 Active Display 一致） |
| Light Sensor、ALS LED、Motor | 警告 | HC010 | 選配模組：腳本用到時，由 Script Studio 的相容性檢查擋 |
| SHT85 #1 | 有 TX 對應時為錯誤，否則警告 | HC011 | 顯示器測試需要溫濕度 |

上表是 **FW 自己回報** 不是 Active 時的規則。**人工停用**（偵測到 Active，人工覆寫成 NA）時不列為錯誤或警告，只出現一則提醒 **HC019**，仍可鎖定：設備可能誤報不存在的 Active，人工停用代表你已確認過。SHT85 #1 人工停用也一樣。
- TX 狀態為 NA 時，該 TX 的 Touch／ALS 一律為 OFF、不可修改。

**翻轉功能**：不是每個產品都有翻轉機構。SuperCarrier 卡片右上角的「翻轉功能」有勾選時，調試介面才顯示翻轉控制並讀取翻轉角度；沒勾時完全不送翻轉指令，Script Studio 也視為沒有翻轉功能。鎖定後不可修改。

**Script Studio（Stage 2）跟著鎖定的配置**：鎖定後 Script Studio 會自動選取並改用這份配置。電源相關設定（電源方案、Pre-Condition 的 Power OFF＋0V／設定電壓／OVP／OCP）都由 Stage 1 定義，Script Studio 不再提供；Touch Test 每片 TX 的測試時間固定 10 秒。Pre-Condition 的溫濕度 #1／#2 與溫箱狀態取樣不能勾選，依 SHT85 是否 Active、有沒有 SuperEcho 自動決定；Hardware Requirements 不需手動確認，會直接顯示是否「與 Stage 1 同步」，缺少的硬體（例如腳本有 Flip Test 但沒勾翻轉功能）會標紅。

**手動調整 CH 對應**：SuperEcho 的「對應 TX」可用下拉選單改；選到已經在別的 CH 的 TX 時，兩個 CH 會對調。按「恢復自動對應」回到預設。

**人工覆寫**：FW 回報的狀態有時不正確（例如 SuperEcho 某 CH 明明有接卻回 NA）。在配置頁點狀態格即可強制設為 Active 或 NA，必須填寫原因。覆寫的格子以橘框顯示「偵測值→覆寫值」，並記錄在鎖定的配置中。

檢查沒有錯誤後按「確認並鎖定配置」。**鎖定後配置凍結**：不能偵測、新增或移除硬體，也不能改覆寫與 CH 對應。要變更請先解除鎖定。

## 連線異常

鎖定後，程式每 2 秒檢查一次各裝置的連線。COM 埠消失、TCP 被關閉或逾時（約 5 秒）時，畫面上方出現紅色「連線異常」橫幅，裝置清單與調試面板也會標示。裝置接回後，程式會重新識別，**必須是同一台裝置**才會自動恢復；換成別的裝置會維持連線異常。

## 調試介面

鎖定後才能使用。依序顯示 SuperEcho、SC1～SC3、電源、樹莓派，可開啟即時監看並查看通訊 Trace：

- **SuperEcho**：各 CH 電流／Feedback／Wakeup／光感／LED 讀值、SHT85、Chamber；馬達「轉一圈」、連續、停止；KL30 電源開關（`DA 57 00 {CH} 01/00`，切斷或恢復該路顯示器的電瓶供電）；LED。
- **SuperCarrier**：BIST 畫面、亮度、電源模式、翻轉角度（有勾翻轉功能時）與各項讀值。上方「全部 TX（整體）」可一次切換 Normal／Sleep／Standby／Power Off 與 BIST 畫面（`FA 57 00 02 01/00/03/02`；Power Off 為關閉 SuperCarrier 電流路徑上的 Power Switch，防止 Sleep 漏電流）。每個 TX 列的電源按鈕送 `FA 57 {TX} 02 xx`。
- **電源**：設定電壓／電流／OVP／OCP、輸出開關、清除保護、即時電壓電流。指令全部來自下方的 SCPI 方言。OVP／OCP 輸入框的初值是第一次讀回的電源設定值（讀回前先顯示額定值；你改過的不會被覆蓋）。
  - **多通道電源（PSW-720／PSW-1080）**：標題下方有「全部通道」控制組，每個按鈕只送一道指令給全部通道，例如 `SOURce:VOLTage:LEVel:IMMediate:AMPLitude 12.50,(@1:3)`；可設定範圍取各通道額定的最小值。下方每個通道各自的控制仍只送該通道，例如 `(@2)`。

調試介面的通訊都在背景執行，各裝置並行讀取，畫面不會因為等待裝置回應而卡住。狀態為 NA 的模組不會被查詢。

### SuperEcho 電源模式同步（1.15.6 起）

舊版硬體的限制：SuperCarrier 切換電源模式時，SuperEcho 也要收到相同的 `FA 57 00 02 {Mode}`，而且順序不能錯。調試介面與 Script Studio 產生的腳本都會自動處理：

| 操作 | 送出順序 |
|---|---|
| 喚醒（Normal，整體或單一 TX） | **先** SuperEcho `FA 57 00 02 01`，**再** SuperCarrier |
| 整體 Sleep／Standby／Power Off | **先** SuperCarrier，**再** SuperEcho 送相同指令 |
| 單一 TX Sleep | 只送 SuperCarrier；送完後若整台機台（所有 SuperCarrier 的所有 Active TX）都已是 Sleep，再對 SuperEcho 送 `FA 57 00 02 00` |
| 單一 TX Standby | 只送 SuperCarrier |

SuperEcho 是否進入 Sleep 只影響 SuperCarrier TX 睡眠時量到的電流大小，不會造成硬體損壞。喚醒時 SuperEcho 沒有回應（已重試一次），就不送 SuperCarrier 並顯示錯誤。沒有 SuperEcho 的配置只送 SuperCarrier。

### 即時監看的實際更新週期

設定的間隔（最小 0.2 秒）是「上一輪全部讀完後，再等多久開始下一輪」，不是固定週期，所以指令不會因為來不及而重疊。同一台裝置的指令一筆一筆排隊（按鈕操作也排在同一個佇列，最多等目前這一筆）；不同裝置各自的 COM 埠並行讀取，但每一輪要等所有裝置都讀完。

**實際週期 ≈ 最慢那台裝置讀一輪的時間＋設定的間隔。** SuperEcho 全部模組都 Active 時一輪要送 34 筆（6 CH × 5 種讀值＋SHT85 ×2＋Motor＋Chamber），所以設 0.5 秒時，實際大約每 1～1.5 秒更新一次（估算值）。某一筆逾時（300 ms，重試 1 次）時，該筆最多再多 0.6 秒。

!!! tip "FTDI 的 Latency Timer"
    SuperCarrier／SuperEcho 透過 FTDI USB 轉序列晶片連線。USB 由電腦主動詢問，晶片會把收到的 byte 先放在緩衝區，等「緩衝區滿（62 bytes）」或「Latency Timer 時間到（預設 16 ms）」才交給電腦。UCS 的回應只有幾個 byte 填不滿緩衝區，所以每筆回應最多會多等 16 ms，34 筆就可能多出約 0.5 秒。

    可在 Windows 裝置管理員調小：連接埠 → 該裝置的 USB Serial Port → 內容 → 連接埠設定 → 進階 → **Latency Timer (msec)** 改成 1，再重新拔插或重開 COM 埠。設定跟著晶片序號記在這台電腦上，換電腦或換裝置要重設。驗證方式：看通訊 Trace 同一筆指令 TX 與 RX 的時間差，改前大多在 15～17 ms，改後應明顯縮短。

## 畫面版面

- 畫面寬度不足（例如小筆電）時，工具列、配置頁與調試介面會出現水平捲軸，不會擠掉欄位內容。
- 配置頁的「裝置清單｜配置示意｜配置檢查」三欄之間有分割線（1.15.6 起），滑鼠移上去變藍色，可左右拖曳調整欄寬。中欄最小寬度放得下整張 SuperEcho 示意圖；空間不夠時中欄自己出現水平捲軸，不會壓到其他控制項。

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

### 一件事一個統一指令

腳本與調試介面只使用「統一指令」，例如設定電壓 `setVoltage`、上電 `applyAndPowerOn`；方言負責把它翻成各電源認得的 SCPI。新增電源時只要寫方言檔，腳本不用改。

| 統一指令 | GW PSW Single | GW PSW-Multi | Chroma 62000P |
|---|---|---|---|
| 設定電壓 `setVoltage` | `SOURce:VOLTage:LEVel:IMMediate:AMPLitude 12.50` | `SOURce:VOLTage:LEVel:IMMediate:AMPLitude 12.50,(@1:3)` | `SOUR:VOLT 12.50` |
| 上電 `applyAndPowerOn` | `APPLy 12.50,3.00` → `OUTPut:STATe ON` | `APPLy 12.50,3.00,(@1:3)` → `OUTPut:STATe:IMMediate ON,(@1:3)` | `SOUR:VOLT 12.50` → `SOUR:CURR 3.00` → `CONFigure:OUTPut ON` |

`APPLy` 一道指令同時設好電壓與電流限制；`SOURce:VOLTage…` 只改電壓，電流限制沿用電源上原本的值。

### 電源規則與 Script Studio 檢查

| 代碼 | 規則 |
|---|---|
| R1 | 一件事一個統一指令，由方言翻譯 |
| R2 | 上電：先設電壓與電流限制，最後才開輸出 |
| R3 | 關電：先關輸出，再把電壓、電流歸零 |
| R4 | 多通道電源（PSW-Multi）所有通道同值，一道指令送 `(@1:N)`（PSW-720 為 `(@1:2)`、PSW-1080 為 `(@1:3)`）；只有針對單一通道的功能才送 `(@n)` |
| R5 | 電壓、電流不可超過額定的 105%；多通道取各通道最小額定 |
| R6 | 指令格式：數值取小數點後 2 位、通道清單寫法、行尾與指令間隔 |

Script Studio 工具列的「📘 SCPI 規則」可查看上述規則，以及目前電源把每個統一指令翻成哪些 SCPI。腳本有 Power Set Up 或 Power Turn OFF 時，驗證清單會檢查以下項目（都是提醒，不擋產生）：

| 代碼 | 出現時機 |
|---|---|
| W010 | 方言的上電不是「先設電壓、電流，最後開輸出」 |
| W011 | 方言的關電第一行不是關輸出 |
| W012 | 多通道電源沒有送全部通道 |
| W013 | 上電電流限制（10 A）超過各通道最小額定的 105% |

內建 4 種方言都符合規則；W010、W011 主要用來檢查自訂的方言檔。

!!! note
    Stage 1 已鎖定的電源沿用鎖定時的方言。為新型號新增方言檔後，要先解除鎖定再重新偵測。程式若裝在沒有寫入權限的資料夾（例如 Program Files），無法建立方言資料夾，只會使用內建方言。

## 設定檔位置

- 硬體配置（TCP 端點、模擬裝置、覆寫、CH 對應、熱插拔設定）：`%LocalAppData%\SuperCarter\Stage1\hardware-config.json`
- SCPI 方言：`{主程式目錄}\config\ScpiDialects\`
