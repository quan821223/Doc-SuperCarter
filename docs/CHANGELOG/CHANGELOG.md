# 📦 CHANGELOG - SuperCarter
> from AMSC
> 所有顯著變更都會記錄在此檔案中。  
> 本專案遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/) 版本規範。

---

## 🔖 [Unreleased]

**✨ 新增**

* feat(Device): 設備連線新增 TCP Client / TCP Server 通訊類型（`CommunicationType.TCPClient` / `TCPServer`），設定頁下拉選單可選擇 TCP-C（手動輸入遠端 IP/Port 主動連線）或 TCP-S（選擇本機網卡 + 監聽 Port，等待單一 client 連入）
* feat(Device): 新增 `TcpClientCommunicationHandler` / `TcpServerCommunicationHandler`，收發資料沿用既有序列埠的 0x0D 0x0A 結尾 + timeout 機制，並串接進 `MultipleCommunicationManager` 連線管理流程

---
## 🔖 [1.12.4] - 2026-09-18

**✨ 新增**

* feat(TestBench): 折疊角度同步機制重新設計，SC 與 SE 改為各自獨立輪詢到位狀態（SC 輪詢自身狀態暫存器 `FA 52 [ch+1] 0B 00`，SE 輪詢六個 channel 到位回報 `DA 52 0B 00 00`），SE 偵測到全部 active channel 到位、或任一端斷線時，會透過共用的 `FoldAngleSyncCts` 讓同一輪的輪詢一起提前結束，不必等到 IdleTime 逾時
* feat(TestBench): 新增獨立的 `FoldAngleSyncBarrier`，將折疊角度同步的 rendezvous 從 `SharedBarrier` 分離，避免 255（SEE10 相機）一併被算入 participant 導致卡死

**🐞 修復**

* fix(TestBench): 修正折疊角度同步 barrier 在「估算參與人數」與「實際呼叫次數」對不上時會永久卡死的問題（機率性卡住，取決於當下測試腳本/角度參數內容是否讓每個已連線通道恰好各觸發一次同步）；改用有 timeout 的 `SignalAndWait`，等不到其他通道最多等到該指令本身的 IdleTime 就會放行並記警告 log，不再無限期卡住
* fix(TestBench): 修正折疊角度到位狀態解析（`ParseFuncFA_Rd0B`），支援單一通道（1 byte payload）與三通道彙整（3 bytes payload）兩種回應格式，分別寫入對應 TX1~TX3 DisplayAngle 與 TouchRawData
* fix(TestBench): 修正 SE 端折疊角度到位輪詢回應（`ParseFuncDA_Rd0B`）誤寫入 TX1~TX3 TouchRawData 的問題，改寫入 `TCondition_DisplayAngle` 欄位記錄原始 hex
* fix(TestBench): 修正 CSV 版本欄位輸出中 TX2/TX3 誤用 HMI1 版本號的問題，改正確對應 HMI2/HMI3（`TBechDataoutput.cs`）
* fix(TestBench): 修正 SE 韌體/硬體版本查詢功能碼，`GET_SEFWver`/`GET_SEHWver` 由 `0xFF` 改為 `0x00`
* fix(TestBench): 修正腳本轉換時折疊角度指令未標記所屬裝置的問題，`DA 52 0B 00 00` 指令統一標記為 `Device = "All"`

**♻️ 調整**

* refactor(TestBench): 硬體/韌體版本顯示同時呈現 ASCII 字元與 Hex（SC/SE/HMI 皆適用），取代原本 `string.Join(".", ArraySegment)` 的呈現方式
* chore(TestBench): `IsFoldAngleSetCommand` 判斷條件改為比對 SE 讀取指令 `DA 52 00~0B 00 00`；`SendAsyncAndReceiveAsync` 觸發折疊角度同步流程不再要求 `command.SyncPoint`
* chore: SoftwareVersion 更新至 1.12.4

---
## 🔖 [1.12.3] - 2026-09-14

**✨ 新增**

* feat(Config): 新增 `UseConfigSoftwareVersion` 開關（`SystemInfo`），預設關閉時一律採用軟體內建版本號；開啟後改讀 appsettings.json 內的 `SoftwareVersion` 欄位
* feat(TestBench): 新增折疊角度設定命令同步流程，SC 端送出 `FA 57 00~03 0B 00 [角度]` 且啟用 SyncPoint 時，會透過 SE 端輪詢 `DA 52 0B 00 00`，直到所有 active channel 到位或超時
* feat(TestBench): 新增 `DA 0B` 折疊角度到位狀態解析，將 6 channel 到位結果彙整為 `AllClosed` / `NotYet` 並寫入已啟用 SC 列的 Touch raw data 欄位，供 CSV 輸出
* feat(Settings): Settings > Camera 新增 CAS40Host 監控服務開關（預設關閉），避免未使用 CAS40 設備的站點整場持續產生 gRPC "waiting for reconnect" 噪音
* feat(Testbench): 左側工具欄新增「樹莓派監控」頁籤，內嵌 WebView2 瀏覽器直接顯示樹莓派上的內部網頁；頁籤內建齒輪圖示可設定/儲存樹莓派 IP、Port（寫回 appsettings.json），並附上求助按鈕開啟手動網路設定教學視窗（含步驟截圖）

**🐞 修復**

* fix(Config): 修正 Debug 模式下啟動時會強制把 appsettings.json 的 `SoftwareVersion` 蓋回程式碼寫死版本號的問題，導致手動修改設定檔版本號永遠無效（移除 `#if DEBUG` 強制覆寫邏輯）
* fix(TestBench): 修正折疊角度狀態輪詢回應格式判斷，改依實際 `DA 0B [DLC] [CH1..CH6] 0D 0A` 共 11 bytes 解析 channel 狀態
* fix(Testbench): 修正 `RefreshPorts` 內 `IsLockStatus` 重置邏輯為指派非比較，會多餘觸發屬性通知的問題
* fix(Settings): 修正「設定」視窗被主視窗蓋住後再次點擊沒有反應的問題，改為將既有視窗帶到最上層，而非每次都重建新視窗實例
* fix(Testbench): 修正 CSV 被其他程式（例如 Excel）打開時彈出阻塞 MessageBox 把背景執行緒卡死的問題，改為寫 log，並在寫入衝突時自動切換新檔名繼續紀錄，不中斷量測

**♻️ 調整**

* refactor(Config): 重構 `App.xaml.cs` 設定檔載入流程，統一為單一入口 `LoadConfiguration()`，依「檔案不存在／整份無法解析／部分欄位缺漏」三種狀態分別處理：缺漏欄位才補上軟體預設值，完全正常的檔案不再被重新寫入；並移除重複、邏輯較弱且會互相覆蓋結果的舊版 `LoadConfig()` / `SaveConfig()`
* chore(Testbench): `LockDeviceConfigView`、監控啟動/停止流程加入 Origin/Action/Trigger/ThreadId 結構化 log 以利追蹤
* chore(Testbench): CSV 寫入前後加上 500ms 門檻的耗時 log，方便定位是寫檔本身卡住還是上游排隊延遲
* docs: 新增 lessons-learned 文件，記錄 CBM 2 秒迴圈逾時與 CSV 寫入卡死的排查案例
* chore: SoftwareVersion 更新至 1.12.3

---
## 🔖 [1.12.1] - 2026-08-08

**✨ 新增**

* feat(Testbench): 新增折疊角度到位偵測（FA5700 觸發後，由 leader SC 執行緒跨線程輪詢 SE 的 DA 52 0B 00 00，直到 active CH 全部到位或 IdleTime 逾時，其餘 SC 執行緒透過 SharedBarrier 一起等待放行）

**♻️ 調整**

* SoftwareVersion 更新至 1.12.1

---
## 🔖 [1.12.0] - 2026-08-05

What's changed since 1.11.5

**✨ 新增**

* 新增 CASDK2Ca200 相關，新增 CSCA410Host 執行檔案作為 bridge
* 完成 CA410 快速量測介面
* 新增光學介面運行流程、005 調適介面
* 新增 CS-LE-005-D Assistant 光源開關、新增光學執行將光源打開
* 更新光學量測 CA410 輔助功能
* 更新 CCT ALS 新的測量方式
* feat(EOL): 新增 HMF_Check_Label_Data 系列測項與 FELD 標籤檢測功能，並改進 Label Sticker 報表（Source 來源選擇、結構化標記排序、Feld 涵蓋率檢查）
* feat(EOL): 新增參數依賴啟用/停用機制（EnabledWhen），支援參數間動態連動
* SampleTestResume 頁面新增 Sample Type 欄位

**🐞 修復**

* 修正 TestBench 監控開關快速連點導致流程重入、狀態錯亂的問題；`IsMonitoring` 屬性補上變更通知，確認停止監控視窗補上 owner window
* fix(Testbench): 修正單一樣品測試時 Temp1/Humi1 於 CSV 輸出為 NA 的問題（`ParseFuncDA_Rd02` 補上 SCIndex/TXChannel 路由邏輯）
* fix(Config): YAML 匯入時單一測項類型改名不再拖累整份設定檔失敗
* feat(EOL): 校正類測項防呆強化，例外時回傳 ERROR 並標記 Fail，不再中斷整個 EOL 測試；缺少 Min/Max 設定時回傳 NOTTEST
* 修正參數表格 IsReadOnly 綁定方向相反的既有 bug
* Fix EOL knob confirmation cancellation handling（旋鈕警告改為 OK/Cancel，取消確認視為 NotTested 而非 Fail）
* 修正 TB 運行下初期埠讀取發生競爭問題，修改監控 1.0 讀取方式
* CA410 連線修復
* 修改功能檢測、sampletest 測試項目與測試內容

**♻️ 調整**

* 移除 `ReceiveDataAsync` 方法，調整 TB 運行監控的暫時 buffer 變數
* 更新 .gitignore，移除相機相關功能檔案
* SoftwareVersion 更新至 1.12.0

## 🔖 [1.11.5] - 2026-05-23
**✨ 新增**

* 新增屬性資料於 sampletest檔案格式當中


**🐞 修復**

* 修改相機硬體偵測時間 2s->5s
* 修改SampleTest 輸出報告格式
* 修正angle屬性取用的數值
* 修改 sampletest 版本讀取 SE FW version
* 修改 sampletest 版本讀取 SE HW version異常

## 🔖 [1.11.4] - 2026-04-27

What's changed since 1.11.3

**✨ 新增**

* 新增外部裝置狀態折線圖
* 新增SuperEcho狀態折線圖
- add bilingual XML comments to ExtTimingKlimaschrankManager methods
- add detailed NLog diagnostics in AdvanceCounterForStatus for status switching,
- update default Logging.LogPath to AppDomain.CurrentDomain.BaseDirectory/logs
- update ROOT_DIR_Path_logs so File > Logs opens the exe-local logs folder
- create the exe-local logs folder during app startup


**🐞 修復**

* 修正外部裝置監控程序未正常更新 bug 
* 修改 TestBench_SC_ResponsePacket 在 parsed.FuncSubAddr == 0x032的條件下處理程序
* fix ROOT_DIR_Path_logs path concatenation to use \\logs instead of logs

**♻️ 調整**

* 修改sampletest輸出資料格式 partnumber, version string padleft.
* rollover, L3 clamp, and _currentNodeGroupIndex updates
* switch ExtTimingKlimaschrankManager logging from Debug output to project NLog
* change NLog file targets from Documents/SuperCarter/logs to ${basedir}/logs
* move NLog internal log file to the exe-local logs directory

## 🔖 [1.11.3] - 2026-04-20

What's changed since 1.11.2

**✨ 新增**

* 新增 --instance_id 與 --device_indexes，支援刻意雙開且避免搶同一台相機
* 在 README.md 與 README_user.md 補上雙開啟動範例
* 將 CLI help 改成左側指令、右側描述的對齊格式
* 讓 OPEN_CAMERA 等待相機初始開啟後再回傳狀態
* 在 SuperCarter 與 SuperEagleEye runtime 加入防誤雙開保護
* 在預覽視窗標題與畫面疊字顯示 --grpc_port、--instance_id、--device_indexes、--save_path
* 拍照與錄影檔名加入毫秒時間戳與 port 標記
* 更新 open_output_folder：顯示實際輸出路徑，並支援 CLI 直接開啟 Explorer

**🐞 修復**

* 修正 refresh_cameras：重新建立邏輯槽位、開啟新連線相機 session，並等待初始開流完成
* 手動 refresh 時將 camera backend 重設回 DSHOW，並允許 backend failover 循環，避免卡在 MSMF

**♻️ 調整**

* 將 SEE10 runtime 版本進版到 1.2.0


## 🔖 [1.11.2] - 2026-04-14

What's changed since 1.11.1

**✨ 新增**

* 新增 HANDOFF.md (Report viewer)
* 新增 README.md (Report viewer)
* add fixed logical slots for cam0..cam9 and expand camera_map.json
* add refresh_cameras/refresh command to rescan devices and reopen sessions
* add HANDOFF.md for next-session continuation

**🐞 修復**

* 修改 SampleTest 報告用詞
* 修改 Touch Config 的 Panel X / Panel Y 套用行為修正 (Report viewer)
* 修改 Touch Panel 預覽來源擴充與修正 (Report viewer)
* 修改 Touch ID_ XY 座標格式解析支援 (Report viewer)
* 修改 Touch_Raw / Touch ID_ XY parser fallback 機制 (Report viewer)
* 修改 Touch Panel 欄位辨識規則修正 (Report viewer)
* 修改 Touch Panel 說明文字更新 (Report viewer)
* 修改 Table 與下方區塊 splitter 調整  (Report viewer)
* 修改左右 panel splitter 保持可用 (Report viewer)
* 修改 Chart 高度控制項版面修正 (Report viewer)
* 修改 Chart 對 XY 類欄位的資料辨識補強 (Report viewer)
* 修改補強 README.md (Report viewer)
* improve device rescan and hot-plug handling for USB camera changes
* force session reopen on topology changes and reset stale capture state


**♻️ 調整**


## 🔖 [1.11.1] - 2026-04-05

What's changed since 1.11.1

**✨ 新增**

**🐞 修復**

* 修正無法監控攝影

**♻️ 調整**

## 🔖 [1.11.0] - 2026-04-01

What's changed since 1.10.4

feat(see10): 強化 runtime 控制、封裝流程、文件內容與版控清理

**✨ 新增**

* 新增 CLI help 指令、優化 help 排版，並於啟動時顯示 runtime 與版本資訊
* 新增對已開啟相機的批次截圖與錄影控制支援
* 新增 SEE 的 build / deploy 腳本，整理封裝流程
* 更新 README 與 README_user，補齊正式指令說明、範例、版本標頭與操作注意事項
* 更新 .gitignore，排除 SEE 本機建置、runtime 與封裝產物
  
**🐞 修復**

* 修復 SEE 在非互動模式下啟動時會阻塞於 CLI 輸入的問題
* 修復相機預覽、關閉流程與 backend fallback 的處理及診斷訊息
* 修復 SuperCarter 對 SEE10 的啟動狀態顯示，明確呈現 runtime 路徑與實際啟動行為

**♻️ 調整**

* 調整 SuperEagleEye 以可見 console 啟動，提升本機除錯能力
* 調整截圖命名流程，將 SuperCarter 的指令名稱傳入 SEE，並統一更新檔名格式
* 對齊本地 dist runtime 路徑、封裝腳本與 csproj 輸出結構
* 重構 SuperCarter 的 SEE 指令解析流程，不再將 camera_id 固定為 cam0
* 支援 camN、數字別名與 all 等相機目標寫法

## 🔖 [1.10.4] - 2026-03-25

What's changed since 1.10.3

**✨ 新增**

**🐞 修復**

* Remedy Monitor 1.0 Powersupply interface not support
* 修改功能檢測 init_function 詢問 SC_FW, SC_HW, SE_FW, SE_HW

**♻️ 調整**

* 移除功能檢測SC_FW, SC_HW測試項目
* 調整功能檢測 Sampletest Volspec 的位置

## 🔖 [1.10.3] - 2026-03-20

What's changed since 1.10.2

**✨ 新增**

* 

**🐞 修復**

*  修正 TB 觸控測試秒數約 5 秒, 座標蒐集 Timeout設定 4.5 秒
  
**♻️ 調整**


## 🔖 [1.10.2] - 2026-03-16

What's changed since 1.10.1

**✨ 新增**

* 新增 CSLE005 分析器
* 新增 CL200A 分析器
* 新增 CL200A 即時顯示架構
* 新增預發送 CL200A 的啟動指令於監控流程當中

**🐞 修復**

* 修改 TB 觸控事件蒐集座標資料的方式
* 修改 TB 觸控事件運行的時間調整
* 修改 IsContinuousCommandSending 的設置
* 修改 sampletest 恢復 第三部分的報告結果
* 修改 ambient test 調控介面
* 修改即時性的 CS_LE005 指令發送方式
* 修改 ALS 監控報告輸出
* 修改 ALS 監控封包解析器流程
* 修改 ALS 監控報告格式
* 修改 ALS 監控 TestParameter 指令項目
* 修改 ALS 監控 FIDM 目標選擇
* 修改ALS 基本參數傳遞綁定
* 修改ALS 基本參數傳遞綁定

  
**♻️ 調整**

* 修正 CL-200A 發送指令
* 修正 ID 30 為固定 CL-200A發送介面


## 🔖 [1.10.1] - 2026-03-09

What's changed since 1.10.0

**✨ 新增**

* 新增 SC SE FIDM 版本名稱的欄位顯示
* 新增功能檢測報告格式中溫度的符號
* 新增功能檢測報告格式中濕度的符號
  
**🐞 修復**

* 修正 Ambient light test 色溫與照度的錯位錯誤
* 修改功能檢測報告格式中顯示，診斷的字串均須顯示

  
**♻️ 調整**

* 移除關於功能檢測報告格式中 3 : Label function的項目


## 🔖 [1.10.0] - 2026-03-05

What's changed since 1.9.8

**✨ 新增**

* 新增 CL-200A 的流程狀態切換(部分完成)
* 新增 CL-200A 的監控流程(部分完成)
* 新增可調整的屬性項目，關於 COM 
* 新增UCS 封包解析器
* 修改 SC SE 裝置版本顯示
* 修改 SC SE 裝置版本封包解析邏輯
* 新增 TB 報告格式 的屬性欄位: chamberstatus
* 新增 TB 報告格式 的屬性欄位: runtime option
* 新增 ParseFuncDA_Rd20 解析器
* 新增判斷是否進行訊號偵測當 runtime option 為外部設備主導時候
* 新增 ambient light light sensor test 即時性面板參數
* 新增 ambient light senser outputdata format
* 新增監控模式 1.0 的二次發送
* 新增監控模式 2.0 的二次發送 (Testbench)
  

**🐞 修復**

* 修改 ambient ligth sensor test 測試流程
* 修改 ambient ligth sensor test 報告書出
* 修改 ambient ligth sensor test 報告格式
* 修改 ambient ligth sensor test 指令
* 修改自動化配置模組的設定 - Lock鎖的邏輯設定
* 修改 TB touch的等待時間
* 修改 TB touch buffer 封包封包分析
* 修改自動化配置模組的版本更新
* 修改 TB 模式下的平行處理程序 Test-Condition, Test-Parameter
* 修改 chamber 模式下的運行機制 - 隨著腳本 block 的數量變化
  

**♻️ 調整**

* 修改 IMonitorStepHandler 繼承的寫法

## 🔖 [1.9.8] - 2026-02-05

What's changed since 1.9.6

**✨ 新增**

**🐞 修復**

* 修改 TB 監控模式腳本指令轉換屬性遺漏 issue (#31)

  
**♻️ 調整**


## 🔖 [1.9.7] - 2026-02-03

What's changed since 1.9.6

**✨ 新增**

* 新增 sampletest 增加 config名稱
* 新增 sampletest hmf 測試程序的啟用開關
* 新增 sampletest 測試資訊於報告內容中，關於 configuration file name 
* 新增 sampletest 測試資訊於報告內容中，關於 HMF file name 
* 新增 腳本資訊於 TB 監控模式報告中
* 新增 軟體版本資訊於 TB 監控模式報告中
* 新增 systeminfo 於 appdata 當中 

**🐞 修復**

* 修改 TB 監控模式報告內容
* 修改 sampletest hmf 測試程序的流程
  
**♻️ 調整**


## 🔖 [1.9.6] - 2026-01-30

What's changed since 1.9.5

**✨ 新增**

**🐞 修復**

* 修改 TB模式 運行策略判斷

**♻️ 調整**


## 🔖 [1.9.5] - 2026-01-23

What's changed since 1.9.4

**✨ 新增**

* 建置FA屬性(為了二次發送)[not test]
  

**🐞 修復**

* 修改 TestBench_config_RuntimeStrategy 載入的條件(誤移AdaptiveRuntimeOptimizationStrategy項目)

**♻️ 調整**

* chore: ReportViewer format

## 🔖 [1.9.4] - 2026-01-22

What's changed since 1.9.3


**✨ 新增**

* 建立Ambient Light Test 腳本編輯頁面
* 建立Color temperature Test 腳本編輯頁面
* 建立Ambient Light Sensor 屬性模組
* 建立Color temperature Test 屬性模組
* 建立 ReportViewer 的草稿

**🐞 修復**

* 修改 TB 模式觸擊測試的參數 
* 修改 TB 模式觸擊流程 
* 修改 COM baudrate 顯示與設定的方式


## 🔖 [1.9.3] - 2026-01-05

What's changed since 1.9.2

**✨ 新增**

* 建置EOL的測試項目

**🐞 修復**

* 修改 sampletest 靜態電流的先行等待時間
* 修改 sampletest 觸控的中間座標的規格


## 🔖 [1.9.3] - 2026-01-05

What's changed since 1.9.2

**✨ 新增**

* 建置EOL的測試項目

**🐞 修復**

* 修改 sampletest 靜態電流的先行等待時間
* 修改 sampletest 觸控的中間座標的規格



## 🔖 [1.9.2] - 2025-12-18

What's changed since 1.9.1

**✨ 新增**

**🐞 修復**

* 修改 sampletest Check_TouchatMiddleCornor_5finger 的允許範圍
* 修改 sampletest Check_TouchatMiddleCornor_10finger 的允許範圍
* 修改 sampletest測試用圖
* 修改 sampletest 目視檢驗的視窗模板

**♻️ 調整**


## 🔖 [1.9.1] - 2025-12-15

What's changed since 1.9.0

**✨ 新增**

* 新增觸控數值卡控策略於 sampletest 測試
* 新增觸控數值卡控描述於 sampletest 的輸出報告中
* 新增 hmf 相關的功能 
* 

**🐞 修復**

* 修改 sampletest 輸出報告中觸控 NG 的描述資訊(原本沒有) 
* 修改 hmf 模組 
  
**♻️ 調整**



## 🔖 [1.9.0] - 2025-11-24

What's changed since 1.7.28

**✨ 新增**

* 新增監控模式選項 - 預設
* 新增監控模式選項 - 與爐子進行同步
* 新增監控模式選項 - 軟體自己運算
* 新增 HMF 檔案讀取
* 新增爐子狀態的選擇欄位於腳本屬性
  
**🐞 修復**

* TB 模式 觸發運行過程鎖住相關參數介面的操作
* 修復封包未接收的狀況(嘗試詢問三次暫存區域)
  
**♻️ 調整**

* 將原先軟體計算部分拆分
* 移除說明的頁面


## 🔖 [1.7.22] - 2025-09-30

What's changed since 1.7.21

**✨ 新增**

* 新增條件切換的紀錄於功能檢測( #28)

**🐞 修復**

* 修改功能檢測的 Echo 溫度顯示

**♻️ 調整**




## 🔖 [1.7.21] - 2025-09-19

What's changed since 1.7.18

**✨ 新增**

* 新增 block 運行的時間控制

**🐞 修復**

* 修改 sampletest 的 serialnumber 的位址
* 修改 sampletest 外觀檢測的文字敘述於輸出的測試報告中
* 修改 Sampletest SE 溫度顯示與計算方式
* 修改  Testbench SE 溫度顯示與計算方式
* 修改 scrolling SE 溫度顯示與計算方式
* 修改 scrolling SE 溫度小數點顯示
* 修正 sampletest 測試項目的文字說明於靜態電流的檢測於特殊電壓下
* 修改 Testbench 時間優化 在 block loop 運行上新增截斷機制
* 修改 Testbench 資料輸出合併電流欄位的數據
* 數據長度從 5 萬行變成 10 萬行

**♻️ 調整**

* 調整 sampletest 的 serialnumber 的頁面位置
* 調整 Testbench FA 系列 04 電壓精度調整
* 調整 Testbench 電流經度顯示(毫安培)
* 調整 Testbench 標題位置
* 移除 功能檢測初期電壓顯示

## 🔖 [1.7.7] - 2025-08-11

What's changed since 1.7.5

**✨ 新增**

* 新增 觸控的監控流程
* 新增 sampletest 建置 wakeup voltage 測試項目
* 新增 obserableobj 繼承項目
* 新增Sampletest 實驗參數配置設定
* 新增 sampletest 關於 app version
* 新增 TB 監控系統 Touch 指令
* 新增 監控功能 轉態更新Testcondition 寫成NA
* 新增感測器配置模組化
* 新增功能檢測 測試項目加入中斷參數
* 新增 sampletest 溫溼度通訊

**🐞 修復**

* 修改 sampletest 測試項目族群的名稱
* 修改 移除Voltage Tolerance 的睡眠模式的監控
* 修改 sampletest 電壓上下限的計算方式
* 修改 sampletest 觸控計時方式
* 修改 sampletest 觸控的運行方式與監控方法
* 修改 sampletest 當結束程序時須使echo進入安培檔位
* 修改 Testbench monitoring 當結束程序時須使echo進入安培檔位
* 修改電壓的計算方式，採用百分比容差
* 修改 sampletest 參數配置的格式
* 修改監控程序的ALS 屬性
* 修改電壓上限計算方式
* 修改電壓移除下限
* 移除 sampletest rawdata欄位
* 修改功能檢測電源供應的設置方式
* 修改IRS (x6)的狀態暫由 預設(x4)替之
* 修改 Sampletest  設置Powermode的統一方法

**♻️ 調整**

* 調整 sampletest 測試的開關機制

## 🔖 [1.7.5] - 2025-08-05

What's changed since 1.7.4

**✨ 新增**

* 新增 觸控的監控流程

**🐞 修復**

* 修改電流顯示方式
* 修改 touch idletime 的時間控制
* 修改監控腳本的位址顯示
* 修改監控程序的目標屬性被清除的動作
* 修改安培檔位的小數點取用的顯示方式
* 修改安培檔位的小數點取用的機制
* 修改即時監控的電流顯示
* 修改監控程序 外部電壓值使其分配給所有通道
* 新增PowerSupplyStatus ON/OFF
* 新增即時監控的安培/微安培 欄位於介面中

**♻️ 調整**

## 🔖 [1.7.4] - 2025-08-04

What's changed since 1.6.48

**✨ 新增**

* 新增 Duration 時間的等待
* 新增 ALS 的欄位

**🐞 修復**

* 修改溫溼度顯示異常
* 修正溫度 offset 的數值
* 修正 TX[n]feedbackVol 輸出錯位
* 修正 TX[n]DisplayAngle 輸出錯位
* 修改 降低 Remote ctrl table 電流設定

**♻️ 調整**

* 調整 ExecuteworkflowAsync 工作排程



## 🔖 [1.6.51] - 2025-07-28

What's changed since 1.6.48

**✨ 新增**

* 新增版本顯示
* 新增對預留的Ack的長度與預設的長度做判斷
* 新增 詢問版本功能 針對 Super-series  FW HW
* 新增 版本功能的屬性 針對 Super-series  FW HW
* 新增 版本功能的顯示 針對 Super-series  FW HW
* 新增 詢問SuperEcho 當前裝置配置 的功能
* 新增 顯示 SuperEcho 當前裝置配置 的功能
* 新增控制面板的選單
* 新增控制面板的後端功能
  - [x] Normal/Sleep
  - [x] Brightness
  - [x] Pattern/Image
  - [x] PowerSupplyVoltage (Remote ctrl)
  - [x] SuperCarrier button Enable/Disable
  - [x] SuperEcho button Enable/Disable
  - [x] Display Power on/off
  - [x] Remote Ctrl Dashboard of Power supply(just "unlock")
  - [x] SuperCarrier SW Reset
  - [x] Read SC/SE - FW/HW ver.
  - [x] Add Sleep sequence (with poweroff)
  - [x] 讀取 superecho 感測器收集的方式

  - [ ] 監控資料輸出的報告異常
  - [ ] 功能檢查電流取用
  - [ ] 功能檢查與設備連結

**🐞 修復**

* 修改 Testbench 偵測硬體裝置流程,採多工形式
* 修改 將 toml 檔案形式修改成 yaml

**♻️ 調整**
UCS_DQA Supercarrier 2.0_20250724.xlsx


## 🔖 [1.6.48] - 2025-07-15

What's changed since 1.6.43

**✨ 新增**

* 新增 DB 系列指令(僅限基礎顏色)
* 新增 Test Bench 運行流程
* 新增 指令分析於 DB 系列(僅限基礎顏色)
* 新增 TestBench 裝置匹配功能
* 新增 TestBench 資料輸出
* 新增 感測器數值即時撥放的功能
* 新增 SuperEcho 感測器偵測機制
* 新增 SuperCarrier 匹配條件
* 新增 Super 系列的即時動態欄位
* 新增 TestBench Lcok 機制
* 新增 TestBench 感測器總表輸出
* 新增 Powermode 指令觸發廣播所有 Comport
* 新增 SuperEcho 電流策略的告知機制
* 新增 動態腳本分配的方法
* 新增 通訊指令的分析器


**🐞 修復**

* 修改 隨插隨拔 Super 裝置偵測方法(採基本PIP識別)
* 修改 Outputdata的預設路徑(監控方法/Testbench)
* 修改 同步運行 (SyncPoint)於 Outputdata 指令的(timeout 5sec)
* 修改 監控流程的 TargetIMG 的設置方式
* 修改 SuperEcho 感測器視圖加入格線
* 修改 Testbench 腳本轉化的程序-> 移動到運行腳本之前
* 修改 執行緒競爭於 Testbench 監控時
* 修改 ShareQ 未正常關閉造成資料截斷的現象(kill all analysisQ token after Finished monitorinng)
* 修改 JSON script editor 預設路徑

**♻️ 調整**

* chore: ignore buld output and archives
* Fited: TestBench TargetIMG function.
* Refactor: Testbench outputdata interface

## 🔖 [1.6.44] - 2025-06-27

What's changed since 1.6.43

**✨ 新增**

* 新增TestBench裝置感測試器的巡覽模式
* 新增腳本儲存提示
* 新增自動偵測 Super-device
* 新增 SuperEcho 硬體裝置的屬性
* 新增 監控功能的頁面

**🐞 修復**

* 修改接收方式改為同步方法於監控模式
* Fixed Power Supply  Detection err
* 修改 Device-mapping table 的屬性變化(顏色)

**♻️ 調整**

* Update TouchPad@v1.7.3
* Update ISP@v5.1
* chore: ignore buld output and archives
* chore: adjust gitignore


## 🔖 [1.6.42] - 2025-06-17

What's changed since 1.6.41

**✨ 新增**

* 新增 SuperEcho 感測器數據為空集合的判斷
* 新增 SampleTest 新增測試項目 bootloader, partnumber
* 新增刷新通訊界面的 matrix
* 新增 TB 硬體更新與 COMPORT選取的更新
* 新增 TB 硬體偵測的更新
* Add Refresh SuperDevice when the SuperDevice be removed.

**🐞 修復**

* 修正 workflowIndex 給 SendAndReceiveDatabatchQ 超出規格的問題
* 修正 SuperEcho 裝置的執行緒異常遭占用
* 修正 TB 頁面
* 修正 監控系統的接收方法
* 修正 TBMM 裝置匹配
* Fit Nlog.config content

**♻️ 調整**

* 修改 SH85 數量 3 -> 2
* 移除 Measurement devices selection and enable SH85
* 移除SH85 卡控項目


## 🔖 [1.6.41] - 2025-06-04

What's changed since 1.6.40

**✨ 新增**

* 新增未知裝置圖示
* 新增基礎類別針對Testbench屬性
* 新增屬性轉化的條件 delaytime => IdleTime
* 新增 監控腳本 觸發清除基礎腳本程序，當觸發清除 TestCondition or TestParameter 後清除該項目的 hashcode


**🐞 修復**

* 修改JSON當中於舊版 delaytime 屬性名稱 轉化成 IdleTime ，使其向下兼容
* 修改LightSensor偵測的部分程式碼
* 修改硬體偵測的superEcho感測器的屬性顏色變化根據本身屬性
* 修改硬體偵測配置方法
* 修改偵測的計算方法
* 修改自動化偵測格式
* 修改 JSON 另存基本腳本的預設檔案名稱


**♻️ 調整**

* 調整 doc文件
* 調整型別通訊概念的型別，由介面改為抽象
* 調整 TestBench 硬體頁面的排版


## 🔖 [1.6.40] - 2025-05-21

What's changed since 1.6.39

**✨ 新增**

* 新增 TestBench 硬體裝置的通訊機制
* 新增 TestBench 用圖

**🐞 修復**

* 修正 通訊接口 發送的流程
* 修正 錯誤訊息回饋的判斷機制

**♻️ 調整**

* TestBench 視覺頁面
* 變數綁定
