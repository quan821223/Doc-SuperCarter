# 📦 CHANGELOG - SuperCarter
> from AMSC
> 所有顯著變更都會記錄在此檔案中。  
> 本專案遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/) 版本規範。

---

## 🔖 [Unreleased]

**♻️ 調整**

* feat(ScriptStudio, HardwareConfig): GW PSW-Multi 的腳本電源設定改為所有通道同值、一道指令送出（例 `APPLy 12.50,3.00,(@1:3)`、`OUTPut:STATe:IMMediate ON,(@1:3)`），比照 Test Script Studio 舊版「所有通道電壓必須相同」；原本只送 `(@1)`。通道範圍依 Stage 1 偵測的通道數（PSW-720 為 `(@1:2)`、PSW-1080 為 `(@1:3)`）。Stage 1 調試介面針對單一通道的操作仍送 `(@n)`。
* feat(HardwareConfig): 調試介面的多通道電源面板，在標題下方新增「全部通道」控制組（設定電壓／電流、OVP/OCP、輸出 ON/OFF、清除保護），一道指令送 `(@1:N)`；可設定範圍取各通道額定的最小值。單通道電源不顯示。模擬電源支援 `(@1:3)`、`(@1,3)` 通道清單。
* feat(HardwareConfig): 電源面板 OVP／OCP 輸入框的初值改用第一次讀回的電源設定值（讀回前先顯示額定值）；使用者改過的值不會被覆蓋。「全部通道」取各通道讀回的最小值。
* feat(ScriptStudio): SCPI 電源規則寫進 Script Studio——工具列新增「📘 SCPI 規則」視窗（規則 R1～R6，以及目前電源把每個統一指令翻成哪些 SCPI 字串）；驗證清單新增 SCPI 規則提醒：W010 方言上電不是「先設電壓電流、最後開輸出」、W011 方言關電不是先關輸出、W012 多通道電源沒送全部通道、W013 上電電流限制超過各通道最小額定的 105%。Stage 1 鎖定的拓樸改記各通道最小額定電壓／電流（`PowerSupplyTopology.MaxChannelCurrentA`）。
* refactor(HardwareConfig): SuperEcho 模組或 SHT85 #1 被人工覆寫成非 Active（人工停用）時，配置檢查不再列為錯誤（HC009／HC011）或警告（HC010），改為一則提醒 HC019，仍可鎖定——設備可能誤報不存在的 Active，人工停用是刻意的決定；FW 自己回報 NA 的規則不變

---
## 🔖 [1.15.6] - 2026-12-21

**⚡ 重要**

* feat(HardwareConfig): 調試介面單一 TX 進入 Sleep 後，若整台機台所有 Active TX 都已睡眠，自動對 SuperEcho 送 `FA 57 00 02 00`（避免全部單獨睡眠後 SuperEcho 仍停在 Normal，影響睡眠電流量測）
* feat(HardwareConfig, ScriptStudio): 依舊版硬體限制自動同步 SuperEcho 電源模式並控管順序——喚醒先對 SuperEcho 送 `FA 57 00 02 01` 再送 SuperCarrier；全部 TX 睡眠／Standby／Power Off 先送 SuperCarrier 再對 SuperEcho 送相同指令；單一 TX 睡眠只有在整台機台都睡著時才送 SuperEcho。Stage 1 調試介面與 Stage 2 產生的腳本皆套用

**✨ 新增**

* feat(HardwareConfig): 鎖定條件放寬為「至少 1 台認得的裝置」——可以只接電源供應器、只接 SuperEcho 或只接 SuperCarrier；缺 SuperCarrier／SuperEcho 只提醒，有接的裝置仍需符合配置規則
* feat(HardwareConfig): SuperCarrier 配置卡片新增「翻轉功能」勾選；沒勾的 SC 在調試介面不顯示、不送翻轉指令，Stage 2 也視為沒有翻轉功能
* feat(HardwareConfig): 調試介面 SuperCarrier 新增「全部 TX」Normal／Sleep／Standby／Power Off（`FA 57 00 02 xx`）
* feat(HardwareConfig): 硬體配置頁、工具列與調試介面在小筆電畫面可水平捲動，不再擠掉欄位內容
* feat(HardwareConfig): 硬體配置分頁三欄（裝置清單｜配置示意｜配置檢查）加入可拖曳分割線；中欄最小寬度放得下整張 SuperEcho 示意圖，不夠寬時中欄自己水平捲動，不再截斷或壓到其他控制項

**🐞 修正**

* fix: 全域 Dispatcher 例外防止灌爆 Log——同一錯誤 60 秒內只記一次完整內容，其餘只累計次數並定期補一行彙總，重複的錯誤也不再觸發存檔（`RepeatedErrorFilter`）
* fix: 畫面繫結集合的執行緒把關（`UiThreadGuard`／`UiCollection<T>`）——Stage 1 的裝置清單、卡片、檢查、調試面板、通訊 Trace 與 Stage 2 的 Block 清單、Preview 拓樸、模組卡片，若在非 UI 執行緒被修改，會在**修改當下**記下呼叫堆疊（Log 直接指出哪個檔案哪一行），並改由 UI 執行緒執行，不讓清單進入不一致狀態；同一來源 60 秒內只記一次
* fix(HardwareConfig): 通訊 Trace 自動捲動改為延後到清單處理完變更才執行，避免在集合變更通知中同步觸發版面配置（擁有者回報「ItemsControl 與其項目來源不一致」）
* fix(HardwareConfig): 調試介面操作與即時監看造成 UI 卡頓——通訊、開關通訊埠與 WMI 列舉移出 UI 執行緒；各裝置並行輪詢、讀值整批套用；只查詢狀態為 Active 的模組；通訊 Trace 改為批次更新

**♻️ 調整**

* refactor(ScriptStudio): 電源設定改由 Stage 1 硬體配置定義——移除 Pre-Condition 的電源區（Power OFF + 0V、設定電壓、OVP／OCP）與工具列的電源方言選擇（改為唯讀顯示 Stage 1 拓樸的方言）；舊腳本的這些欄位讀取時忽略
* refactor(ScriptStudio): Touch Test 每片 TX 測試時間固定 10 s，欄位不可調整
* refactor(ScriptStudio): Pre-Condition 環境取樣（溫濕度 #1／#2、溫箱狀態）改為唯讀，依 Stage 1 配置的 SHT85／SuperEcho 狀態自動決定
* refactor(ScriptStudio): Hardware Requirements 拿掉手動「我已確認」，改為自動顯示與 Stage 1 鎖定配置的同步狀態；Stage 1 鎖定後 Studio 自動改選該配置

**📝 文件與其他**

* chore: SoftwareVersion 更新至 1.15.6

---
## 🔖 [1.15.5] - 2026-12-21

**✨ 新增**

* feat(HardwareConfig): 新增 Hardware Configuration（Stage 1）頁面：依 USB 晶片判斷後自動偵測 SuperCarrier／SuperEcho／Video Source／電源（GW PSW、Chroma 62000P，Serial 與 TCP），顯示各裝置狀態與配置示意（TX→CH 自動指派），依佈局規則 HC001～HC015 檢查後「確認並鎖定」；支援熱插拔、偵測進度條；鎖定後的配置即 Script Studio 的目前生效拓樸
* feat(HardwareConfig): 人工覆寫 FW 回報錯誤的狀態（例：SuperEcho CH 有接卻回 NA，原因必填、記錄在鎖定快照）；模擬裝置可在沒有實機時跑完整流程
* feat(HardwareConfig): 調試介面（鎖定後可用）：SuperEcho → SC1～3 → 電源 → 樹莓派 依序顯示；即時監看 meter、SuperEcho 各 CH 讀值與馬達控制、SuperCarrier BIST 畫面／亮度／電源模式／翻轉、電源設定電壓電流 OVP/OCP 與輸出開關（只用本軟體 SCPI 方言）、通訊 Trace
* feat(HardwareConfig): 鎖定後硬體配置凍結（不可偵測、新增或移除）；COM／TCP 斷線顯示「連線異常」，確認是同一台裝置後自動恢復
* feat(HardwareConfig): SuperEcho「對應 TX」可手動調整（選已使用的 TX 時兩個 CH 對調，可恢復自動對應）
* feat(HardwareConfig): SuperCarrier TX 為 NA 時 Touch／ALS 跟著停用；Touch／ALS 改以 ON／OFF 顯示；SHT85 只保留 #1、#2
* feat(Scpi): 電源 SCPI 方言庫 `config\ScpiDialects\*.scpi.json`，Stage 1 調試、Stage 2 Script Studio、Stage 3 執行共用；首次使用自動匯出內建方言為可編輯範例，Script Studio 可開啟資料夾與重新載入
* feat(Scpi): 每個方言必須支援基本指令集（設定電壓／電流、OVP／OCP、讀電壓／電流、輸出 ON／OFF），缺少時不載入並列出缺少項目
* feat(ScriptStudio): 依 `doc/UCS-Protocol` 補齊待確認的協定碼：feedback／WakeUp（`DA 52 0D 01|02`）、Current（`DA 52 0C 00`）、Diagnostic（`FA 52 {TX} 04 01`）、Brightness_RxSW（`FA 52 {TX} 01 01`）、Voltage_RxSW（`FA 52 {TX} 04 02`）、LED/PCB_RxSW（`FA 52 {TX} 04 03`）
* feat(CanGateway): 升級至 SCR Ethernet Protocol V1.2 —— CAN 路數由 3 擴充為最多 6（CAN1～6），筆數依 Pi5 回傳動態處理不再寫死；支援一孔多路（雙通道卡）的 `3-1#2` 孔位寫法；孔位圖同一實體孔可顯示多路；START／STOP_CAN_TX、SET／GET_SIGNAL_VALUE 的 channel 可用 0 代表全部已接上
* feat(CanGateway): 新增 V1.2 選用命令 HELP、GET_CAN_MACROS、RUN_CAN_MACRO（Hardware Config 分頁可列出並執行 DQA-PI 預錄 CAN 巨集、查命令說明）

**🐞 修正**

* fix(HardwareConfig): 配置檢查沒有錯誤時「確認並鎖定配置」仍無法按壓
* fix(ScriptStudio): GW PSW-Multi 方言通道語法由 `, (1)` 改為手冊的 `,(@1)`；PSW-720 被誤判為單通道；Chroma 62000P `*IDN?` 判斷放寬為所有 620xxP 機型
* fix(ScriptStudio): SuperCarrier／SuperEcho 的 HW、FW 版本指令子碼對調（SC HW=06、FW=07；SE HW=00、FW=01）
* fix(ScriptStudio): Motor Status 改用文件的 `DA 52 03 00 00`（一次回傳 6 顆馬達狀態）
* fix(CanGateway): CAN Gateway 畫面出現 `3-1#2` 無法對應 —— 原本只認 3 路、忽略每個 USB 孔的第 2 路；現正確處理 6 路雙通道配置

**📝 文件與其他**

* docs(UCS-Protocol): SuperEcho SHT85 溫濕度感測器更正為 2 組（#1、#2），#3 為筆誤；狀態封包 Data3 標為保留
* chore: SoftwareVersion 更新至 1.15.5

---
## 🔖 [1.15.4] - 2026-12-17

**✨ 新增**

* feat(ScriptStudio): 新增 Test Script Studio（Stage 2 測試腳本設定）：Setup 表單（Pre-Condition、可命名 Block、7 大核心模組＋外部拍照擴充模組）⇄ 唯讀執行計畫（Logical／依拓樸 Expanded）雙模式；硬體需求自動推導並與 Stage 1 拓樸比對、使用者確認；SCPI 電源方言（GW PSW 單路／多路、Chroma 62012P、IEEE 488.2 通用＋外部 JSON）；即時驗證 E001～E016／W001～W009 與估時；共用指令 @Key、Ctrl+H 全部取代（預覽＋單步復原）、Undo/Redo；萬不得已的自訂插入指令以錨點補丁保存（Needs Review／Suspended／Orphaned）；`.scscript.json` Schema v2.0
* feat(ScriptStudio): 電源 APPLY 的電流參數依手冊限制在額定輸出電流的 0%～105%，超出時執行計畫顯示警告
* feat(ScriptStudio): Pre-Condition 版本紀錄新增 FIDM & SuperCarrier Version 8 項（FIDM PN/SN/Version、HW、SW(app+bootloader)、bootloader、app、TCON (TDDI) FW、Touch (TDDI) FW、LCM），指令 `FA 52 {TX} 00 xx`、每片 TX 各問一次；每項有勾選框決定是否詢問，預設全部詢問。原本的 Display SW/HW Version（子碼對調錯誤）由此取代

---
## 🔖 [1.15.3] - 2026-12-16

**✨ 新增**

* feat(Camera): 相機設定頁精簡為程式路徑、狀態與 Start see10／Stop see10／Refresh status／GUI 四個按鈕；GUI 按鈕在 see10 未執行時帶 `--gui` 啟動，已在執行則送 gRPC `OPEN_DASHBOARD`（see10 尚未支援時提示在 see10 視窗輸入 `gui`）
* feat(Camera): 移除 Snapshot／錄影／開啟輸出資料夾按鈕與 Legacy Camera Script (tmp.py) 區塊；CAS40Host Runtime 設定移到獨立的 CAS40Host 分頁
* chore(Camera): 隨附的相機模組 SuperEagleEye 更新為 1.4.1（相機模組不在 git 內，需另外放到 `bin\<Debug|Release>\dist\SuperEagleEye_dist`）

**🐞 修復**

* fix(SampleTest): 靜態電流測試項目（Ubmin/Ubnorm/Ubspec/Ubmax，含 Python 腳本版）量測前一律先喚醒、再進入睡眠，不再沿用上一個測項留下的睡眠狀態；喚醒與睡眠的等待時間沿用功能檢測設定「Power mode Entry Idle Time」的 Normal Mode／Sleep Mode
* fix(SampleTest): 測試開始與每個測試項目執行前清除通訊暫存的範圍，從所選 SuperCarrier 擴大到已連線的 SuperEcho（靜態電流、感測器量測來源）與電源供應器

---
## 🔖 [1.15.2] - 2026-12-16

> 1.15.1 是實機測試用的內部版本，沒有正式發布；1.15.0 之後的變更都列在 1.15.2。

**✨ 新增**

* feat(CanGateway): SuperCarrier 1.1 Pi5 Ethernet Protocol V1.2 控制頁面——CANoe 式介面（Measurement 工具列、Hardware Channel 卡＋Preflight、Symbol Explorer、Signal Watch、Hardware Config、Trace），主畫面導覽新增入口
* feat(CanGateway): 按 Connect 時記住 Pi5 IP/Port（最近 8 筆）；Disconnect 或關閉 SuperCarter 前，先對還在送 Tx 的 Channel 送 STOP_CAN_TX；Python SDK 新增 `s.can`（set_signal/get_signal/status/start_tx/stop_tx）
* feat(SampleTest): Python 測試腳本 session 執行環境（Named Pipe JSON-RPC、以邏輯裝置名稱取代 COM/TCP、前置條件由 C# 執行、量測點回填 Rawdata、逾時與兩段式取消），首個試點為「Function at Ubmax - Get Quiescent current (uA)」；Robot Framework 入口隱藏封存
* feat(Testbench): CSV 異常標記取代一律顯示的 NA——`DISCONNECTED`、`TIMEOUT`、`INCOMPLETE`、`NAK(描述)`、`MISMATCH`、`LENGTH_ERR`、`OUT_OF_RANGE`、`TOUCH_*`；每次執行另產生與 CSV 同檔名的通訊異常日誌 `.txt`。規則見 `doc/Testbench-CommunicationAnomaly.md`

**🐞 修復**

* fix(Testbench): 觸控座標讀取改用 sync byte 掃描切 frame，支援一次讀到多筆或未對齊的緩衝區
* fix(Testbench): 觸控座標只收完整 frame（66 bytes、DLC 0x3F、0D 0A 結尾），修正 CSV 觸控欄位大量 NA；ACK `C3 0D 0A` 不再每輪刷錯誤 log
* fix(Testbench): 監控測試通訊異常處理（原 PR #47：重送補強、CSV 異常標記、通訊異常日誌）——#47 當時合併進 #46 的分支，沒有進到 develop，1.15.1 實機（2026-12-15）因此仍出現 191 列異常 NA。本次重新合入 develop，規則見 `doc/Testbench-CommunicationAnomaly.md`
* fix(Testbench): 沒有回應或回應不完整時，先多等 300 ms 把晚到的 bytes 收完再決定要不要重送；實機 log 中逾時當下常只收到前半截（例 `FA 01`），直接重送會讓第一份回應錯位到下一個指令
* fix(Testbench): CSV 的 `NAK` 標記帶上錯誤碼的簡短描述，例如 `NAK(格式錯誤)`、`NAK(I2C無ACK)`，依《UCS for Stress & DVPV_20260413》的負響應錯誤碼；完整說明寫在 log 與通訊異常日誌
* fix(Testbench): 收到 `0xEC` 或回應 head byte 不符時，異常標記寫不進 CSV——解析器會把回應的 bytes 填進功能碼/TX（或不填），標記找不到對應欄位；改為依送出的封包決定欄位
* fix(SampleTest): 功能檢測每個測試項目執行前，都會先清除目前所選 SuperCarrier 通訊介面的輸入與輸出暫存，避免上一個測項殘留的封包被下一個測項誤讀；清除失敗只記警告 log，不中斷該測項

**♻️ 調整**

* chore: 新增多 agent 協作規則（CLAUDE.md），一律走 PR，禁止直接推送 develop/main
* chore: SoftwareVersion 更新至 1.15.2

---
## 🔖 [1.15.0] - 2026-12-02

**🐞 修復**

* fix(SampleTest): 每次開始測試前，先清除目前所選 SuperCarrier 通訊介面的輸入與輸出緩衝區，避免上一輪殘留封包干擾新一輪測試結果

**♻️ 調整**

* chore: SoftwareVersion 更新至 1.15.0

---
## 🔖 [1.14.2] - 2026-11-27

**🐞 修復**

* fix(Testbench): DTC 自動停止的提示視窗實機測試時完全沒跳出來——根因是門檻設 1 時，監控迴圈還沒真正停下來之前，佇列裡其他 TX 通道的 NG 封包陸續被處理到，`MonitorErrorPolicyEngine.RecordErrorAndShouldStop()` 每一筆都回報「該停了」，造成 230 毫秒內連環觸發 3 次自動停止流程（3 次 toast、3 次 CSV 補寫），`Notification.Wpf` 無法乾淨處理瞬間連續 3 次呼叫，視覺上像完全沒跳出來，CSV 也因此看起來像連續出現好幾筆 NG。已在 `MonitorErrorPolicyCoordinator` 新增一次性鎖，同一次監控執行期間自動停止只會真正觸發一次

---
## 🔖 [1.14.1] - 2026-11-27

**🐞 修復**

* fix(Testbench): DTC 自動停止觸發時，造成停止的那一筆資料沒有流進 CSV——CSV 寫入靠另一組 `OP_type.Dataouput` 封包觸發，跟 DTC 判定走的是不同非同步路徑，`StopImmediately()` 取消執行迴圈與分析執行緒時，觸發錯誤那一輪的 Dataoutput 封包很可能還沒被處理到就被取消掉。改為偵測到該停止時，在取消前先補寫這筆資料
* fix(Testbench): `TBenchCommunicationResultHandler.Append` 包住整條封包解析（含 DTC 判定→自動停止提示視窗）的 `catch (Exception)` 原本完全沒記錄例外內容，任何例外都會被無聲吞掉。補上完整的例外訊息與堆疊記錄

**♻️ 調整**

* chore: SoftwareVersion 更新至 1.14.1

---
## 🔖 [1.14.0] - 2026-11-26

**✨ 新增**

* feat(Testbench): Error Handling Policy 新增可勾選的「偵測指標」清單（目前為 DTC），任一 TX 通道、任一 DUT 回報 NG 即累計一次錯誤；ThresholdStop 門檻改為整個監控執行期間累計（不再每個 MainLoop 重置），達到門檻或 StopImmediately 時自動停止監控迴圈，並同步寫入 NLog 記錄、彈出提示訊息、即時顯示目前錯誤累計數/門檻。新增 `MonitorErrorPolicyEngine`／`MonitorErrorPolicyCoordinator`／`DtcErrorIndicatorDetector` 等可獨立測試的核心類別，並補上對應單元測試與軟體整合測試

**🐞 修復**

* fix(Testbench): 修正 `TestBenchViewModel.IsThresholdPolicySelected` 判斷條件錯誤比對 `ContinueExecution` 而非 `ThresholdStop` 的問題
* fix(Testbench): DTC 自動停止偵測到異常後，監控迴圈實際上沒有真的停下來——`StopImmediately()` 呼叫的 `MonitorExecutionEngine.CancelRunningStep()` 只是設一個沒人檢查的旗標，完全沒作用。改為 `RunAsync` 自己建立連結用的 `_executionCts` 並傳給執行迴圈，`StopImmediately()` 改成直接取消它，讓手動停止與 DTC 自動停止都能真正中斷監控迴圈
* fix(Testbench): DTC 自動停止跳出的提示視窗原本用會搶焦點、阻斷 UI 執行緒的 `MessageBox.Show`，改成跟專案裡其他提示一致的非阻斷 toast 通知，不再搶走使用者正在做的操作

**♻️ 調整**

* chore: SoftwareVersion 更新至 1.14.0

---
## 🔖 [1.13.6] - 2026-11-23

**🐞 修復**

* fix(SampleTest): 版本類測試項目（`Check_FIDM_PNpartnumber_version`／`Check_FIDM_HW_version`／`Check_FIDM_SW_version`／`Check_FIDM_Bootloader_version`／`Check_TCON_FW_version`／`Check_Touch_FW_version`／`Check_Display_LCM_version`／`Check_FIDM_app_version_version`）、`Check_SC_DTC`、No.40 左轉燈（`Check_LeftTurnLamp_No40`）原本完全沒有把 send/receive 封包記錄到 NLog，通訊異常時無法回溯；新增 `SampleTestEventCollection.LogCommunicationPacket`，統一寫入既有的 `CommunicationLog` NLog target，payload 內含 `TestId`/`TestName` 方便追溯
* fix(SampleTest): `init_function` 裡 SC/SE HW·FW 版本查詢原本只記錄 Send、沒有記錄 Receive，補上缺少的 Receive 記錄
* fix(SampleTest): Setup（`init_function`）／Teardown（`Check_PowerSupply_Poweroff`）在切換 FIDM/Echo 的 Normal／Sleep 模式前，補上「先開電源並等待穩定」的時序，避免裝置還沒上電就收到模式切換指令
* fix(SampleTest): `SetSCPowermodeStatus`、電源供應器送指令（`OUTPut:STATe ON`/`APPLy ...`）補上 NLog 封包記錄；修正 `SetSCPowermodeStatus` 的 `Normal` 分支裡，SC1/SC2/SC3 的 NLog 記錄誤把訊息寫成 `"SC1/2/3 Sleep"`、RawData 也記成 Sleep 指令 bytes 的問題（應為 Normal 指令與對應 bytes）
* fix(SampleTest): No.40 左轉燈人工確認對話框文字修正為「左方向燈是否打開？」

**♻️ 調整**

* refactor(SampleTest): `HmfInteractiveModel.Archive`（報告歸檔檔名）改為包含客戶（`strCustomer`）、FIDM 序號（`FIDM_SERIAL_number`）、ID 碼（`strIDnumber`），並改用 `TestDate` 而非系統時間作為日期來源，格式改為 `SC_SR_{客戶}_{Project}_{FIDM序號}_{SampleID}_{型號}_{ID碼}_{TestDate yyyyMMddHH}_en`
* refactor(SampleTest): Setup/Teardown 測試項目新增 `RequiredPowerMode`（`DeviceState.Normal`／`DeviceState.Sleep`），改用 `SampleTestItem_UCS.RequiredPowerMode` + `CheckTeststate` 的通用模式切換機制，取代 `init_function` 內原本寫死呼叫 `SetSCPowermodeStatus(Normal)` 的做法
* refactor(Device): Super Echo 感測器（`SensorBinding`）→ TX 通道綁定邏輯，改成依實際連接的 SuperCarrier 數量（1/2/3 顆）分別套用固定分配規則；核心邏輯抽成可單獨測試的 `TestBenchDevicePropertiesStatueViewModel.ApplySensorBindings`，並補上陣列邊界保護（3 顆 SuperCarrier 且每顆 3 個 TX 都 Active 時，原本會因為 SensorBindings 數量不足發生 IndexOutOfRange，現在會安全跳過超出範圍的分配）；新增測試 `TestBenchDevicePropertiesStatueViewModel_SensorBindingTests`
* chore: SoftwareVersion 更新至 1.13.6（1.13.4／1.13.5 未單獨發布）

---
## 🔖 [1.13.1] - 2026-10-30

**✨ 新增**

* feat(SampleTest): 新增 No.40 TCP Client 左方向燈人工檢測項目（`Check_LeftTurnLamp_No40`，`TestId = 0x04FA000C`）
* 執行時確認 No.40 為 `192.168.1.29:5023` 且已連線；未連線時可選擇重試或結束
* 連線成功後發送 `CAN SEND RDCU_Li_SaftLiSt RDCU_LturnlampOutputstatus=1 CH=vcan0`（含 CRLF），再由使用者確認左方是否開啟並判定 Pass/Fail

**♻️ 調整**

* chore: SoftwareVersion 更新至 1.13.1

---
## 🔖 [1.13.0] - 2026-10-27

**✨ 新增**

* feat(Device): 設備連線新增 TCP Client / TCP Server 通訊類型（`CommunicationType.TCPClient` / `TCPServer`），設定頁下拉選單可選擇 TCP-C（手動輸入遠端 IP/Port 主動連線）或 TCP-S（選擇本機網卡 + 監聽 Port，等待單一 client 連入）
* feat(Device): 新增 `TcpClientCommunicationHandler` / `TcpServerCommunicationHandler`，收發資料沿用既有序列埠的 0x0D 0x0A 結尾 + timeout 機制，並串接進 `MultipleCommunicationManager` 連線管理流程
* feat(SampleTest): 在「全選」旁新增「恢復預設排序」按鈕（`ResetTestItemOrderCommand`），可單純把 `Model.TestItems` 的順序恢復成程式預設順序，不影響目前的勾選狀態與規格上下限
* feat(SampleTest): 再新增「恢復排序」按鈕（`RestoreConfigOrderCommand`），依目前設定檔記錄的順序（`Model.lsTestItems`）恢復 `Model.TestItems` 排序，同樣不影響勾選狀態與規格上下限；若設定檔記錄的測試項目與目前程式版本對不上，會跳出提醒並記錄 log
* feat(SampleTest): 測試項目可在「詳細設定」對話框選擇執行方式為「連結 Python 腳本」（新增「新增自訂測試項目」按鈕＋`TestItemDetailDialog`），執行時依 TestId 自動查找對應腳本改呼叫判斷 Pass/Fail，不影響原本維持原生 C# 執行方式的既有測試項目；詳見提案文件「方向 A」
* feat: 新增「Robot Framework 預覽（PoC）」視窗（工具選單），示範 C# 當 Robot Framework 官方 Remote Library（XML-RPC）伺服器、人工確認對話框照舊、結果透過 Listener 回報並輸出報告的端到端最小可行版；完全獨立於既有 Sample Test 畫面，詳見提案文件「方向 B」

**🐞 修復**

* fix(SampleTest): 修正 Sample Test 測試項目清單（`Model.TestItems`）在拖曳排序後，執行測試（`ExecuteCancelTestProgram`）會被重置回預設順序的問題；新增 `SampleTestItemOrderMerger` 負責把使用者排序套用回重建後的測試項目清單，Setup/Teardown 項目仍固定在執行序列頭尾
* fix(SampleTest): 匯入 YAML 設定檔（`ImportSampleTestConfigCommand`）時，現在會一併套用設定檔中記錄的測試項目順序；若設定檔與目前程式版本的測試項目不完全一致（新增/刪除/TestId 對不上），會盡量合併並跳出提醒對話框，同時記錄說明文字到 log
* fix(SampleTest): 修正 `PythonLinkedTestExecutor` 呼叫連結的 Python 腳本時沒有強制指定編碼的問題，繁中 Windows 上 Python 預設 stdout 是 `cp950`，腳本印出的中文訊息會變亂碼；改成固定走 UTF-8（不帶 BOM）並用 `PYTHONIOENCODING=utf-8` 強制 Python 子行程也用 UTF-8
* fix(SampleTest): 修正方向 A / 方向 B 的腳本查找只能靠 GitHub 同步快取（`TestScriptRepositorySync`）、本機完全沒有落地位置的問題；改成本機優先、GitHub 同步快取墊底，且建置時會自動把 `tools/PythonLinkedTestItem`、`tools/RobotFramework` 複製進 `bin/Debug`／`bin/Release` 底下的 `TestScripts/`，使用者不需要每次都連網從 GitHub 拉

**♻️ 調整**

* refactor(SampleTest): 版本識別改為以使用者輸入的目標字串搜尋解碼後的完整 RX payload（`RxPayloadContainsExpected`）；RX 即使夾帶 header、checksum 或其他參數，只要包含目標值即判定 Pass（套用項目：FIDM PN、FIDM HW (PCBA)、FIDM SW、FIDM bootloader、TCON FW、Touch FW、Display LCM；空白目標仍判定 Fail，字串比對維持大小寫相符）
* chore: SoftwareVersion 更新至 1.13.0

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
