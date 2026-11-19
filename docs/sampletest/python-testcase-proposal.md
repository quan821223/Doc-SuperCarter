# 提案：讓測試者自行編輯 Sample Test 測試內容

> 狀態（2026-10-19 更新）：**方向 A 與方向 B 都已有初版實作**，兩者皆不影響既有 UI 與既有測試項目的運作。詳見本文件最後「實作狀態」章節的實際檔案位置與使用方式；本章節以下內容維持原本撰寫時的設計說明。

## 0. 目標與限制（先把邊界畫清楚）

這份提案要解決的核心問題，以及討論過程中確認過的限制條件：

1. **核心需求**：測試者希望自己編輯/增減「功能檢測的測試內容」，不需要每次都改 C# 程式碼、重新編譯、重新部署。
2. **結果記錄與報告輸出維持現狀**：這個功能的本質是「執行各種測試、記錄結果、最終輸出成報告」，不管底層怎麼改，最終都要能繼續餵進現有的 `TestResult` / `TestReport` / `ExportReportAsync` 報告輸出流程，報告格式不能因此改變。
3. **人工目視判斷「照舊」**：目前有不少測試項目（例如「Check Housing Without any damages」「Check no Blistering」這類外觀檢查）會跳出 WPF 對話框讓人工目視判斷 Pass/Fail。這個使用者體驗要維持原樣，不管底層改成什麼架構。
4. **WPF 介面本身可以調整**：現有 Sample Test 畫面（測試項目清單、拖曳排序、全選、恢復排序等功能，見「Sample Test TestItems 流程」頁面）不是不能動，如果新方案需要調整 UI 角色或呈現方式，是可以接受的，不是非得完全照目前樣子不可。
5. **盡量站在巨人的肩膀上**：優先考慮成熟、現成的做法，而不是自己從零發明一套協定/格式。

基於以上，底下提出兩個可行方向，並說明兩者的差異與取捨，而不是只給單一答案。

## 1. 現況

目前 `Model.TestItems` 裡每一個測試項目的實際測試邏輯，都是寫死在 C# 的 `TestAction`（`Func<SampleTestItem_UCS, Task<TestResult>>`）delegate，統一定義在 `SampleTestViewModel.InitializeModelTestitem()`（約 60 幾個項目）與 `SampleTestEventCollection.cs`（約 68 個對應的測試方法）裡。這些方法的共同形狀是：

1. 讀取該測試項目的欄位（`RequiredVoltageUb`、`TestSpecMinimum`/`TestSpecMaximum`、`RequiredPowerMode` 等前置條件）。
2. 透過 `MultipleCommunicationManager` 對裝置做讀寫（例如 `SendRdDataAsync`）。
3. 用 `logger.LogCommunication` 等方式記錄過程。
4. 回傳 `TestResult { Status, Message, Rawdata, TestCondition, TestTime }`。

**代價**：新增、刪除、修改一個測試項目的邏輯，都要改 C# 程式碼並重新編譯、重新部署整個應用程式。

## 2. 既有機制評估

在規劃前已實際檢視專案裡所有看起來跟「腳本」「Python」有關的程式碼，結論如下：

| 既有機制 | 實際用途 | 能否沿用 |
| --- | --- | --- |
| `Model/Script/*`、`CustomScriptEditor.cs`、`View/Script/CommandEditor.xaml` | TestBench 監控用的**裝置指令序列編輯器**：把 byte 指令序列化成 XML/JSON，照序播放給 `MultipleCommunicationManager` | 不適合。這是另一個領域（固定格式的裝置指令腳本），不是通用程式執行引擎，跟「用 Python 寫測試判斷邏輯」是不同問題 |
| `IronPython`（`.csproj` 引用 3.4.2）、`Microsoft.Scripting.Hosting` | 全專案搜尋**沒有任何** `ScriptEngine`/`ScriptScope`/`Python.CreateEngine` 呼叫，所有 `IronPython.*` 的 `using` 都是沒用到的 dead import | 不建議。等於是完全沒被用起來的依賴，IronPython 本身生態也落後 CPython（沒有 cv2/numpy 等常見函式庫的官方支援） |
| `PythonInstaller.cs` | 一次性檢查/安裝系統 CPython、寫一支暫存腳本、用 `Process.Start("python", ...)` 執行並讀 stdout | 可以當輕量方案（方向 A）的起點：已經有「檢查/安裝 CPython、執行一支腳本」的雛形，只是目前是一次性呼叫，沒有結構化的請求/回應協定 |
| `Util/XMLToPythonConverter.cs` | 把 XML 測試序列定義轉成 Python 程式碼字串的產生器 | 不適用。是程式碼產生工具，不是執行引擎 |
| **`GrpcServer/See10ProcessService.cs` + `GRPC_ServiceImpl.cs`** | 啟動一支**外部、PyInstaller 打包的 Python 執行檔**（`SuperEagleEye.exe`）當子行程、帶認證 token，之後透過 **gRPC**（非 stdout 解析）做結構化雙向溝通 | 專案裡唯一「C# 平台 + 外部 Python 行程」已經跑在 production 的成熟模式，兩個方向都可以參考其「啟動子行程 + 結構化溝通」的做法 |

## 3. 什麼是 Robot Framework（簡介）

Robot Framework（簡稱 RF）是一個成熟的開源**關鍵字驅動（keyword-driven）測試自動化框架**，核心概念：

- 測試案例寫在**純文字/表格格式**的 `.robot` 檔案裡（`Settings` / `Test Cases` / `Keywords` 區塊），語法接近自然語言，不需要會寫程式也能增減、調整測試案例的內容與順序——這正好對應「測試者自己編輯測試內容」的需求。
- 實際的動作（Keyword）由**函式庫（Library）**實作，官方與社群已經有大量現成函式庫（HTTP、資料庫、Process、Dialogs 等），也可以自己寫。
- RF 本身用 Python 寫成，但函式庫不一定要用 Python——RF 定義了一套標準的 **Remote Library 介面**（基於 XML-RPC，語言無關），讓任何語言（包含 C#/.NET）都能實作一個「遠端函式庫伺服器」，RF 呼叫起來就跟呼叫本機函式庫一樣。
- RF 內建**Listener API**，可以在測試執行過程中即時收到「某個測試案例開始/結束、狀態是什麼」等事件，不需要等執行完才去解析報告檔。
- RF 本身也會產生自己的 `report.html`/`log.html`/`output.xml`，但這不是必要的——可以只用它的執行引擎 + Listener，把結果另外接到自己的報告系統。

簡單說：RF 提供了「測試案例用文字描述、動作由外部函式庫實作、執行狀態可即時串流」這一整套現成的基礎建設，不用自己重新發明。

## 4. 兩個可行方向

### 方向 A：測試項目直接連結一支 Python 檔案（輕量，延伸現有 WPF 介面）

**核心概念**：現有的 Sample Test 畫面（測試項目清單、拖曳排序、勾選、規格上下限、恢復排序按鈕等）完全保留當作「測試項目的管理介面」，只是每個測試項目多一個欄位——**連結到一支 `.py` 檔案的路徑**。測試者要新增/修改測試邏輯，就是編輯或替換對應的 `.py` 檔案，不用碰 C#。

依照 Python 腳本的職責範圍，有兩種深度可以選：

- **A-1（建議起點）：Python 只做判斷邏輯，C# 仍負責所有裝置 I/O。**
  流程是：C# 依照該測試項目宣告的前置條件（`RequiredVoltageUb`、`RequiredPowerMode` 等）完成裝置讀寫、把讀到的原始資料整理成簡單的資料（例如一組數值），寫成一個暫存的 JSON 檔或以 stdin 傳入，呼叫 `python <連結的.py檔路徑>`，腳本讀取輸入、做判斷（例如跟 `TestSpecMinimum`/`TestSpecMaximum` 比較），把 `{ "status": "Pass/Fail", "message": "...", "rawdata": "..." }` 用 stdout 印出或寫到另一個暫存檔，C# 讀回來組成 `TestResult`。
  - 優點：不需要 gRPC/protobuf，不需要常駐 worker，實作成本最低；因為 Python 完全不碰裝置，不會有協定邏輯分裂成兩份的風險；腳本出錯最多只是這個暫存檔案格式不對，容易除錯。
  - 限制：測試者只能客製化「怎麼判斷一組已知數值」，沒辦法讓 Python 腳本自己決定要送什麼新的裝置指令。如果多數測試項目的客製化需求其實就是「換個門檻/換個判斷邏輯」而不是「發明新的裝置互動流程」，這個限制通常可以接受。

- **A-2（進階）：Python 可以主動呼叫裝置 I/O（回呼 C#）。**
  跟 A-1 的差異是：執行期間 C# 額外提供一個簡單的本機 API（例如一個只在這次呼叫期間存在的本機 HTTP/Named Pipe 端點），Python 腳本執行中可以呼叫它做「讀寫暫存器」「延遲」「記錄 log」等動作，而不是只能用 C# 事先準備好的資料。
  - 優點：客製化彈性大很多，測試者可以寫出全新的互動流程。
  - 代價：複雜度大幅提高（需要設計請求/回應格式、處理逾時、處理 Python 腳本同時發很多請求等），其實就是上一版提案裡「常駐 gRPC worker」的精神，只是把通訊方式換成更輕量的本機 API。如果真的走到這一步，不如直接評估方向 B（Robot Framework），因為多語言、多函式庫、執行報告這些基礎建設 RF 都已經做好了。

**跟現有排序/合併機制的相容性**：A-1/A-2 都不需要改動這次已經做好的 `SampleTestItemOrderMerger`、`Model.lsTestItems` 匯出入、「恢復預設排序」「恢復排序」兩顆按鈕——這些都還是在管理「測試項目這筆資料」（只是多了一個 `ExecutionMode` 設定），跟測試邏輯怎麼執行是分開的兩件事。

### 方向 B：導入 Robot Framework

**核心概念**：測試內容搬到 `.robot` 檔案，由 Robot Framework 當測試執行引擎與排序/選擇的 source of truth，C# 退居成「裝置通訊 + 人工對話框」的服務提供者。

- **測試內容的編輯**：測試者直接編輯 `.robot` 檔案（或用現成的 RF 編輯器，例如 VS Code 的 Robot Framework 延伸套件），用表格描述每個測試案例要呼叫哪些 Keyword、帶什麼參數（規格上下限等）。這就是 RF 的核心賣點，比方向 A 的「一個測試項目一支 .py 檔」更進一步：連「測試項目的清單與順序」本身也變成純文字、版本控制友善的格式。
- **裝置通訊**：C# 實作一個 **Remote Library 伺服器**（RF 官方的 XML-RPC 介面），把現有 `SampleTestEventCollection` 的測試方法／`MultipleCommunicationManager` 包裝成一個個 RF Keyword。裝置通訊協定完全留在 C#，不用重寫，也不用自己設計一套新的 RPC contract——沿用 RF 自己定義好的介面。
- **人工目視判斷「照舊」**：這類項目一樣包成一個 Keyword（例如 `Manual Inspect With Dialog`），RF 呼叫到它時，C# 就跳出跟現在一模一樣的 `SampleTestingCheckDialog`，等使用者按 Pass/Fail 才回傳結果給 RF。使用者體驗完全不變，只是多了一層「誰來呼叫」的外殼。
- **結果回填報告**：用 RF 內建的 Listener API（純設定、不用改 RF 核心），即時把每個測試案例的結果（Pass/Fail/訊息/時間）串流回 C#，照樣塞進現有的 `TestResult`／`TestReport`／`ExportReportAsync` 流程，報告格式、輸出方式完全不變，符合「結果最終還是要輸出到報告」的限制。

**對現有 WPF 介面的影響**：測試項目的「排序」「增減」這件事的主場會從 SuperCarter 畫面上的拖曳，搬到 `.robot` 檔案本身的案例順序。既然這次已經確認「WPF 不用照目前的樣子」，這個影響是可以接受的，但還是要明確決定：Sample Test 畫面未來要變成「唯讀顯示目前 `.robot` 案例清單與執行進度」，還是乾脆讓 `.robot` 檔案完全取代畫面上的測試項目清單？這是導入方向 B 時需要先定案的 UI/UX 問題。

## 5. 增減 testcase 的流程（兩方向對照）

| 情境 | 方向 A | 方向 B（Robot Framework） |
| --- | --- | --- |
| 新增測試項目 | 在 Sample Test 畫面新增一筆項目（或在 catalog 設定檔新增 metadata），設定/連結一支 `.py` 檔 | 在 `.robot` 檔案新增一個 Test Case 區塊 |
| 刪除測試項目 | 從清單/catalog 移除該筆，`.py` 檔可保留 | 從 `.robot` 檔案移除該 Test Case 區塊 |
| 調整測試邏輯 | 直接編輯連結的 `.py` 檔 | 編輯 Test Case 用到的 Keyword 參數，或修改 Keyword 本身（C# Remote Library 或額外的 Python Keyword 函式庫） |
| 舊設定檔跟目前版本對不上 | 直接沿用這次已經做好的 `SampleTestItemOrderMerger` 合併＋提醒機制 | RF 本身執行時找不到對應 Keyword/變數會直接報錯中止，需要額外設計「跳過找不到的項目並提醒」的包裝邏輯，RF 沒有現成對應這個情境的機制 |

## 6. 執行／運行考量

- **單一測試項目失敗的隔離**：不管哪個方向，單一測試項目（Python 腳本例外、逾時、或 Keyword 執行失敗）都應該只讓該項目回報 `Fail`，不中斷整個測試序列。方向 A 比照現有 `ExecuteTestItemAsync` 的例外處理方式即可；方向 B 可利用 RF 本身對單一 Test Case 失敗後是否繼續執行下一個案例的設定（RF 預設行為就是繼續跑下一個案例，不會整個中止）。
- **共享狀態**：目前測試執行中會有一個 `RuntimeTestContext`（裝置目前電壓、電源模式、顯示模式等）在測試項目之間傳遞並逐步更新。方向 A 需要在每次呼叫 `.py` 腳本時把相關欄位傳入/傳出；方向 B 則是在 Remote Library 的 Keyword 參數/回傳值裡定義對應欄位。兩者都建議維持由 C# 當「目前狀態」的權威來源，腳本/Keyword 只讀取最新狀態、回傳要更新的欄位，不要讓外部自己持有一份副本。
- **取消/逾時**：方向 A 在呼叫外部 Python 行程時設定 timeout、逾時就視為該項目 Fail 並強制結束行程；方向 B 則是 RF 本身有逾時設定（`Test Timeout`/`Keyword Timeout`），C# 這邊只要讓使用者按下「中止測試」時能讓 RF 行程收到中止訊號即可。

## 7. 風險與成本

- **方向 A**：
  - 腳本來源的信任/安全性：若允許使用者自行編輯/新增 `.py` 腳本，需要考慮腳本執行的權限範圍。
  - A-1 若未來發現客製化彈性不夠（測試者真的需要自己決定裝置互動流程），會有一次架構升級到 A-2 或方向 B 的成本。
  - 需要確保使用者環境裝有相容版本的 Python（可沿用 `PythonInstaller.cs` 的檢查/安裝邏輯）。
- **方向 B**：
  - 導入一整套新的執行環境（Python + Robot Framework + 自訂 Remote Library），學習成本比方向 A 高，團隊需要熟悉 RF 的語法與除錯方式。
  - 原本「舊設定檔跟目前程式版本對不上就盡量合併並提醒」這套機制，RF 沒有對應的現成設計，需要額外包一層才能達到一樣的容錯程度。
  - 現有 Sample Test 畫面的角色需要重新定案（唯讀顯示 vs. 完全交給 `.robot` 檔案管理），有 UI/UX 改版成本。
  - 長期換來的是完整的測試框架生態系：執行報告、標籤篩選、平行執行、CI 整合等，若未來測試規模持續成長，這些現成能力的價值會隨規模放大。

## 8. 建議與下一步

- 兩個方向不是互斥的：方向 A 的「測試項目連結外部腳本」可以先落地，驗證「測試者自己寫邏輯、不用重新編譯」這個核心需求是否真的被滿足、客製化深度夠不夠；如果之後發現需要更強的彈性或更完整的測試框架能力，再評估升級到方向 B，屆時方向 A 已經累積的「哪些測試項目需要客製化邏輯」的經驗，也能直接轉換成 RF 的 `.robot` 內容。
- 建議的落地順序（如果要往下走）：
  1. 先用方向 A-1 做一個最小可行版本（1～2 個現有測試項目改成連結 `.py` 檔），驗證「C# 讀資料 → Python 判斷 → C# 收結果回填報告」這條路徑可行、延遲可接受。
  2. 蒐集測試者實際想客製化的內容，確認 A-1 的「只做判斷邏輯」限制是否足夠，或真的需要 A-2／方向 B 的裝置互動能力。
  3. 若確定要長期投資完整測試框架，再評估導入方向 B，並同時定案 Sample Test 畫面的新角色。

## 9. 實作狀態（2026-10-19）

兩個方向都已經有初版實作（方向 A-1 的範圍；方向 B 的端到端最小可行版），**兩者皆不影響既有 UI 與既有測試項目的運作**。

### 方向 A（已實作：A-1，判斷邏輯版）

- 資料模型：`SampleTestItem_UCS.ExecutionMode`（`TestExecutionMode`：`Native` / `PythonScript` / `RobotFramework`）與 `IsCustomItem`、`HmfInteractiveModel.CustomTestItems`。
- 腳本查找與同步：`SuperCarter/Model/SampleTestModel/TestScriptRepositorySync.cs`，執行時依測試項目的 **TestId**（檔名規則 `0x{TestId:X8}.py`）自動查找腳本，查找順序為**本機優先**（應用程式目錄下的 `TestScripts\python\`，建置時由 `SuperCarter.csproj` 自動複製 `tools/PythonLinkedTestItem/**/*`）、**GitHub 同步快取墊底**（`%LocalAppData%\SuperCarter\TestScriptsCache`，透過畫面上「重新整理腳本庫」手動觸發，不自動發背景網路請求）。
- 執行引擎：`SuperCarter/Model/SampleTestModel/PythonLinkedTestExecutor.cs`（`BuildRequestJson`/`ParseResponseJson` 是純函式，`ExecuteAsync` 負責呼叫 `python <腳本路徑>`、把請求 JSON 寫進 stdin、讀 stdout 解析結果，逾時/例外一律轉成 `Fail` 的 `TestResult`，不會中斷整個測試序列）。
- 接線：`SampleTestViewModel.ExecuteTestItemAsync` 依 `ExecutionMode` 判斷要走原生 C# `TestAction`、`PythonLinkedTestExecutor` 或 `RobotFrameworkTestExecutor`；`InitializeModelTestitem` 會把 `Model.CustomTestItems` 併入預設項目池，沿用既有的 `SampleTestItemOrderMerger`、排序持久化、「恢復預設排序」「恢復排序」、匯出入合併提醒機制。
- UI：`SampleTestView.xaml` 的 DataGrid 顯示執行方式並提供「詳細設定」按鈕開啟 `TestItemDetailDialog`（以單選鈕切換執行方式、檢視對應 TestId 腳本狀態，自訂項目可在此刪除）；工具列新增「新增自訂測試項目」與「重新整理腳本庫」按鈕。
- 測試：`SuperCarter.Tests.XUnit/SampleTest/PythonLinkedTestExecutorTests.cs`（測 JSON 請求/回應純函式）與 `SuperCarter.Tests.XUnit/SampleTest/TestScriptRepositorySyncTests.cs`（測本機優先、GitHub 快取墊底的查找順序）。
- 範例腳本：`tools/PythonLinkedTestItem/sample_voltage_check.py` + `README.md`，建置時自動複製到 `TestScripts\python\`，可依 `0x{TestId:X8}.py` 命名規則直接使用或複製改寫。
- **編碼**：整個 stdin/stdout JSON 合約固定走 UTF-8（不帶 BOM），C# 端會透過 `PYTHONIOENCODING=utf-8` 環境變數強制 Python 子行程也用 UTF-8——這是實際用範例腳本測試時才發現的真實 bug：繁中 Windows 上 Python 預設 stdout 編碼是 `cp950`，沒有強制指定的話，腳本印出的中文 `message` 會變亂碼，已修正並確認過實際位元組正確。
- **尚未實作**：A-2（Python 回呼 C# 做裝置 I/O）——目前腳本只能拿到 `item.Context`（`RuntimeTestContext`）當輸入，不能主動發裝置指令。

### 方向 B（已實作：端到端最小可行版，不是正式整合）

- `SuperCarter/RobotFrameworkBridge/`：`XmlRpcCodec.cs`（手刻的最小 XML-RPC 編解碼）、`RfKeywordRegistry.cs`（只註冊 `Check Numeric Value In Range` 與 `Manual Inspect With Dialog` 兩個 Keyword，後者直接重用既有的 `SampleTestingCheckDialog`）、`RfXmlRpcServer.cs`（`HttpListener` 伺服器，實作 `get_keyword_names`/`get_keyword_arguments`/`run_keyword`，外加自訂的 `report_result`）、`RfXmlRpcServerHost.cs` 與 `RobotFrameworkTestExecutor.cs`（供 Sample Test 測試項目選擇 `RobotFramework` 執行模式時依 `0x{TestId:X8}.robot` 查找並執行，同樣採本機 `TestScripts\robot\` 優先、GitHub 同步快取墊底）。
- `View/RobotFrameworkBridge/RobotFrameworkPreviewWindow.xaml(.cs)`：獨立視窗，工具選單新增「Robot Framework 預覽（PoC）」項目開啟，不影響既有 Sample Test 畫面。報告輸出重用 `TestResult`/`TestReport` 資料類別（沒有直接呼叫 `TextReportExporter`，因為它跟完整的 `HmfInteractiveModel` 高度耦合）。
- `tools/RobotFramework/`：`sample_suite.robot`、`superscarter_listener.py`、`README.md`（怎麼安裝 Robot Framework、怎麼跑，建置時亦會複製至 `TestScripts\robot\`）。
- 測試：`SuperCarter.Tests.XUnit/RobotFrameworkBridge/XmlRpcCodecTests.cs`（純 XML 編解碼邏輯，不需要真的啟動伺服器或裝 Robot Framework）。
- **尚未實作**：把現有 68 個測試方法包成正式的 Keyword 庫、把 Sample Test 畫面真正交給 `.robot` 檔案管理——這些都是第 8 節「建議與下一步」裡設想的後續階段，目前只是驗證整條鏈路可行的 PoC。
