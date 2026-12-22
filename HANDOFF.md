# HANDOFF

本 repo 已新增 VS Code workspace 設定於 `.vscode/settings.json`：

```json
{
  "editor.renderWhitespace": "all",
  "diffEditor.ignoreTrimWhitespace": false,
  "files.trimTrailingWhitespace": false
}
```

用途：

- 顯示所有空白字元
- diff 不忽略行尾空白差異
- 儲存時不自動刪除行尾空白

## 工作慣例（每次 Tool-SuperCarter 開發/修改功能都要做，不用等提醒）

1. **文件同步**：只要 Tool-SuperCarter 有功能異動（新增/修改/刪除），都要同步更新**兩個地方**的文件：
   - `D:\YQHubRepo\Tool-SuperCarter` 本身的 `CHANGELOG.md` / `HANDOFF.md` 或相關 `doc/*.md`。
   - 本 repo（Doc-SuperCarter）對應的文件（`HANDOFF.md`、`docs/**/*.md`、`docs/CHANGELOG/CHANGELOG.md`）。
2. **測試同步**：新增/修改功能時，驗證用的測試要直接寫進 `SuperCarter.Tests.XUnit`（目前唯一會被 CI 實際執行、有真正測試內容的專案；`SuperCarterTests` 目前測試都被註解掉，暫不使用）。修正 bug 時也要連同相關的既有測試一起更新，不要讓測試與行為脫節。

## SampleTest：`Model.TestItems` 排序持久化修正（2026-10-12）

- **問題**：Sample Test 頁面的測試項目清單在使用者拖曳排序後，執行測試會跑回寫死在程式碼裡的預設順序。
- **修法**：新增 `SampleTestItemOrderMerger`，依使用者排序／匯入設定檔的順序重新排列重建後的測試項目清單；Setup/Teardown 項目執行時仍固定在頭尾；匯入設定檔若與目前程式版本的測試項目對不上，會合併並提醒。詳見 Tool-SuperCarter 的 `HANDOFF.md` 與本站的「Sample Test TestItems 流程」「Python 測試項目方案」頁面。
- **後續追加（1）**：在「全選」旁新增「恢復預設排序」按鈕，可單純把測試項目順序改回程式預設順序，不影響勾選狀態與規格上下限。
- **後續追加（2）**：再新增「恢復排序」按鈕，依目前設定檔記錄的順序（上次匯入/匯出時記下的 `lsTestItems`）恢復排序，對不上時會提醒並記 log；兩顆按鈕名稱相近，若使用者回饋混淆可調整命名。
- **後續追加（3，2026-10-14）**：「Python 測試項目方案」頁面改版為比較兩個方向：方向 A（測試項目連結一支 `.py` 檔案，延伸現有 WPF 介面）與方向 B（導入 Robot Framework，測試內容搬到 `.robot` 檔案，透過官方 Remote Library + Listener 介面整合 C#，人工目視判斷對話框維持原樣）。
- **後續追加（4，2026-10-15）：方向 A / 方向 B 都已落地實作**，兩者皆不影響既有 UI 與既有測試項目：方向 A 讓任意測試項目（含自訂新增項目）可在「詳細設定」（`TestItemDetailDialog`）選擇執行方式（原生 C# / 連結 Python 腳本 / Robot Framework），執行當下依 `TestId`（`0x{TestId:X8}.py` / `.robot`）自動查找對應腳本；方向 B 新增一個完全獨立的「Robot Framework 預覽（PoC）」視窗，示範 C# 當官方 Remote Library（XML-RPC）伺服器、人工對話框照舊、結果透過 Listener 回報並輸出報告，只示範 2 個 Keyword，不是正式把 68 個測試方法都包裝成 Keyword。詳見 Tool-SuperCarter 的 `HANDOFF.md`。
- **後續追加（5，2026-10-15）**：補上方向 A 的範例腳本（`tools/PythonLinkedTestItem/`），並修正一個實測才發現的編碼 bug：繁中 Windows 上 Python 預設 stdout 是 `cp950`，不強制指定編碼的話腳本印出的中文訊息會變亂碼；已改成固定 UTF-8（不帶 BOM）+ `PYTHONIOENCODING=utf-8`。
- **後續追加（6，2026-10-19）**：腳本查找（`TestScriptRepositorySync`）改為「本機優先（應用程式目錄下 `TestScripts\python\`、`TestScripts\robot\`，建置時由 `SuperCarter.csproj` 自動從 `tools/` 複製）、GitHub 同步快取墊底」，避免沒網路或未手動同步時直接失敗；並同步修正提案文件、README 與 CHANGELOG 中殘留的舊版「手動選檔案」描述。
- **後續追加（7，2026-10-27，v1.13.0）**：Sample Test 版本識別（FIDM PN / HW / SW / bootloader、TCON FW、Touch FW、Display LCM）改為以 `RxPayloadContainsExpected` 比對解碼後的完整 RX payload，只要包含目標字串即判定 Pass（空白目標仍為 Fail，維持大小寫相符）。
- **後續追加（8，2026-10-30，v1.13.1）**：Sample Test 新增 No.40 TCP Client 左方向燈人工檢測項目（`Check_LeftTurnLamp_No40`，`TestId = 0x04FA000C`），確認 No.40 設定為 `192.168.1.29:5023` 且已連線後，發送 `CAN SEND RDCU_Li_SaftLiSt RDCU_LturnlampOutputstatus=1 CH=vcan0\r\n`，再由使用者目視確認左方方向燈開啟狀態並判定 Pass/Fail。
- **（後續追加 9、10 尚未同步到本頁，為 Tool-SuperCarter 既有待辦事項，見其 `HANDOFF.md`：方向 A-2 Python 回呼、編碼修復、左轉燈可編輯指令視窗、`TestDate` 自動重設。）**
- **後續追加（11，2026-11-19）**：Sample Test 版本類測試項目（FIDM PN / HW / SW / bootloader、TCON FW、Touch FW、Display LCM、app version）、`Check_SC_DTC`、No.40 左轉燈（`Check_LeftTurnLamp_No40`）原本完全沒有把通訊的 send/receive 封包記錄到 NLog，導致通訊異常時查不出原因；`init_function` 裡 SC/SE 的 HW/FW 版本查詢也只記錄了 Send、沒記錄 Receive。新增 `SampleTestEventCollection.LogCommunicationPacket`，統一寫入既有的 `CommunicationLog` NLog target（`Communication/*_Trace.log`），payload 內附上 `TestId`/`TestName`，方便事後從 log 直接看出是哪個測試項目送出/收到的封包。範圍刻意限定在版本類測試項目與 No.40（不含其餘已經有 Send+Receive 記錄的 `Check_Quiescent_Current_*`/`Get_FIDM_*` 系列，也不集中改 `MultipleCommunicationManager` 影響到 SampleTest 以外的模組），新增測試 `SampleTestEventCollection_CommunicationLogTests`。詳見 Tool-SuperCarter 的 `HANDOFF.md` 後續追加（11）。
- **後續追加（12，2026-11-19）**：`HmfInteractiveModel.Archive`（報告歸檔檔名）格式調整，新增客戶（`strCustomer`）、FIDM 序號（`FIDM_SERIAL_number`）、ID 碼（`strIDnumber`）三個欄位，日期來源從系統目前時間改為 `TestDate`（測試當天日期）；`SoftwareVersion` 同步升到 `1.13.4`。這是使用者直接手動修改、非透過 Claude 對話產生的改動，確認後補上文件記錄。詳見 Tool-SuperCarter 的 `HANDOFF.md` 後續追加（12）。
- **後續追加（13，2026-11-23，v1.13.6）**：使用者再次手動改動程式碼：Setup/Teardown 電源時序調整（切換 Normal/Sleep 模式前先開電源並等待穩定）、Setup/Teardown 改用 `RequiredPowerMode` + `CheckTeststate` 的通用模式切換機制、`SetSCPowermodeStatus`／電源供應器送指令補上 NLog 封包記錄、No.40 左轉燈對話框文字修正、Super Echo 感測器→TX 通道綁定邏輯依 SuperCarrier 數量（1/2/3 顆）重寫。Claude 檢查改動時發現並修正一個 bug（`SetSCPowermodeStatus` 的 Normal 分支 NLog 記錄誤植 Sleep 的訊息/bytes），並把感測器綁定邏輯抽成可測試的 `TestBenchDevicePropertiesStatueViewModel.ApplySensorBindings`、新增測試 `TestBenchDevicePropertiesStatueViewModel_SensorBindingTests`（原本完全沒有測試覆蓋）。`SoftwareVersion` 升到 `1.13.6`（跳過未單獨發布的 1.13.4/1.13.5）。詳見 Tool-SuperCarter 的 `HANDOFF.md` 後續追加（13）。
- **後續追加（14，2026-11-26，v1.14.0）**：新增 Test Bench 監控的「Error Handling Policy」DTC 自動停止功能（任一 TX 通道、任一 DUT 回報 NG 即累計一次錯誤，達門檻或 StopImmediately 自動停止監控迴圈），新增 `MonitorErrorPolicyEngine`／`MonitorErrorPolicyCoordinator`／`DtcErrorIndicatorDetector`。實機測試後發現並修正兩個 bug：(1) `StopImmediately()` 原本呼叫的 `CancelRunningStep()` 只設一個沒人檢查的旗標、完全沒作用，監控迴圈偵測到異常後實際上沒停下來，改為用連結的 `CancellationTokenSource` 真正中斷執行迴圈；(2) 自動停止跳出的提示視窗原本用會搶焦點、阻斷 UI 執行緒的 `MessageBox.Show`，改成非阻斷 toast 通知。`SoftwareVersion` 升到 `1.14.0`，已合併進 `develop`/`main` 並建立 tag `v1.14.0`。詳見 Tool-SuperCarter 的 `HANDOFF.md` 後續追加（14）。
- **後續追加（15，2026-11-27，v1.14.1）**：1.14.0 發布後使用者再度實機測試，回報兩個新問題：(1) 觸發自動停止的那一筆資料沒有流進 CSV——根因是 CSV 寫入靠另一組 `OP_type.Dataouput` 封包觸發，跟 DTC 判定走的是不同非同步路徑，`StopImmediately()` 取消執行迴圈與分析執行緒時，觸發錯誤那一輪的 Dataoutput 封包很可能根本還沒被處理到就被取消掉，改為偵測到該停止時在取消前先補寫這筆資料（`TestbenchMonitorProgram.FlushCsvRowForErrorEvent`）；(2) 自動停止跳出的提示視窗完全沒顯示——追查後發現 `TBenchCommunicationResultHandler.Append` 包住整段封包解析的 `catch (Exception)` 原本完全沒記錄例外內容，任何例外都會被無聲吞掉，已補上完整例外記錄，但無法在沒有硬體的環境下確認這就是根因，需要使用者再驗證。這次的 CSV 補寫修正因為牽涉到 `App.Config`/`ApplicationServices` 在測試環境下無法建構（跟既有 16 個失敗測試同一類限制），沒有對應的自動化測試。`SoftwareVersion` 升到 `1.14.1`，已合併進 `develop`/`main` 並建立 tag `v1.14.1`。詳見 Tool-SuperCarter 的 `HANDOFF.md` 第 15 項。
- **後續追加（16，2026-11-27，v1.14.2）**：1.14.1 發布後提示視窗仍然沒跳出來，這次使用者提供了實機 log，直接看出真正根因：門檻設 1 時，`[ErrorHandling]` 在 230 毫秒內連續觸發 3 次（TX1/TX2/TX3 各一次 NG），對應的提示視窗觸發點也確實印了 3 次——程式碼真的有執行，不是被例外吞掉，而是 `MonitorErrorPolicyEngine.RecordErrorAndShouldStop()` 一旦超過門檻就每一筆都回報「該停了」，監控迴圈真正停下來前佇列裡其他 TX 通道的 NG 封包陸續被處理到，連環觸發 3 次自動停止流程（3 次 toast、3 次 CSV 補寫），`Notification.Wpf` 無法乾淨處理瞬間連續 3 次呼叫，視覺上像完全沒跳出來，CSV 也因此看起來像連續出現好幾筆 NG。已在 `MonitorErrorPolicyCoordinator` 新增一次性鎖（`Start()` 時重置），同一次監控執行期間自動停止只會真正觸發一次，新增 3 個對應迴歸測試。`SoftwareVersion` 升到 `1.14.2`，已合併進 `develop`/`main` 並建立 tag `v1.14.2`。詳見 Tool-SuperCarter 的 `HANDOFF.md` 第 16 項。
- **後續追加（17，2026-12-16，v1.15.0～1.15.2）**：已同步 1.15.0 與 1.15.2 的 CHANGELOG（1.15.1 為實機測試用的內部版本，未正式發布，變更併入 1.15.2）。1.15.2 的重點是監控測試 CSV 的異常 NA：原本修正的 PR #47 沒有進到 develop，這次重新合入，並補上先等 300 ms 寬限再重送、`NAK(描述)`、標記欄位依送出的封包決定。`docs/monitoring/csv-export.md` 新增「異常標記」章節，`docs/monitoring/logging.md` 新增「通訊異常日誌」章節。完整規則見 Tool-SuperCarter 的 `doc/Testbench-CommunicationAnomaly.md`。
- **後續追加（18，2026-12-21，v1.15.3～1.15.5）**：同步 1.15.3、1.15.4、1.15.5 的 CHANGELOG（本分支疊在尚未合併的 `docs/release-1.15.2` 之上）。1.15.5 新增 Stage 1 硬體配置頁與 Stage 1／2／3 共用的 SCPI 方言庫，新增使用說明 `docs/connection/hardware-config.md`（偵測、配置規則與鎖定、連線異常、調試介面、模擬裝置、自訂 SCPI 方言與基本指令集）。SHT85 只有 2 組（#3 為筆誤），Tool-SuperCarter 的 `doc/UCS-Protocol` 已一併更正。
- **後續追加（19，2026-12-22，v1.15.6）**：同步 1.15.6 的 CHANGELOG（Tool-SuperCarter PR #63～#69）。`docs/connection/hardware-config.md` 更新：SuperEcho 模組狀態判斷與查詢指令表、HC009／HC010／HC011 兩級檢查、Stage 2 電源與 Touch 時間改由 Stage 1 定義、SuperEcho 電源模式同步順序、即時監看實際週期與 FTDI Latency Timer、配置頁分割線；`docs/monitoring/logging.md` 新增重複例外防灌爆與畫面執行緒錯誤的說明。待擁有者決定：HC009 是否改為警告（或人工覆寫時降為警告），Tool-SuperCarter 的 `HANDOFF.md` 有記錄。
