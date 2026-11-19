# Sample Test：`Model.TestItems` 系統管理流程圖

> 對應程式碼（Tool-SuperCarter repo）：`SuperCarter/ViewModel/SampleTestVM/SampleTestViewModel.cs`、`SuperCarter/ViewModel/SampleTestVM/SampleTestItemOrderMerger.cs`

## 涵蓋範圍

這份流程圖說明 `Model.TestItems`（Sample Test 頁面的測試項目清單，一個 `ObservableCollection<SampleTestItem_UCS>`）在以下情境下如何被建立、排序、執行、匯出、匯入：

- 應用程式啟動 / `SampleTestViewModel` 建構
- 使用者在 `SampleTestView.xaml` 的 `DataGrid` 上用滑鼠拖曳（GongSolutions DragDrop）調整測試項目順序
- 按下執行鍵（`ExecuteCancelTestProgram`）執行測試
- 按下「恢復預設排序」按鈕（`ResetTestItemOrderCommand`）
- 按下「恢復排序」按鈕（`RestoreConfigOrderCommand`，依目前設定檔記錄的順序恢復）
- 匯出設定（`ExportSampleTestConfigCommand`）
- 匯入設定（`ImportSampleTestConfigCommand`，YAML）

## 流程圖

```mermaid
flowchart TD
    Start([SampleTestViewModel 建構]) --> Init[InitializeModelTestitem 無排序依據<br/>建立固定順序的預設測試項目清單]
    Init --> Bound[Model.TestItems 綁定到 DataGrid]

    Bound --> Drag[使用者在 DataGrid 拖曳排序<br/>GongSolutions DragDrop 直接改變<br/>Model.TestItems 這個 ObservableCollection 的順序]
    Drag --> Bound

    Bound --> Run{按下 ExecuteCancelTestProgram}
    Run --> Snap[SnapshotSelections 依目前順序<br/>記錄每個項目的 TestId / IsSelected / SpecMin / SpecMax]
    Snap --> ReInit[InitializeModelTestitem<br/>帶入 Snapshot 的 TestId 順序]
    ReInit --> Merge1[SampleTestItemOrderMerger.Merge<br/>把重建後的預設清單依該順序重新排列]
    Merge1 --> Restore[RestoreSelections<br/>依 TestId 還原 IsSelected / SpecMin / SpecMax]
    Restore --> AddST[AddSetupTeardownItems<br/>固定把 Init 插到最前、Shutdown 插到最後]
    AddST --> Exec[逐項執行 ExecuteTestItemAsync]

    Bound --> ResetBtn{按下 恢復預設排序 按鈕}
    ResetBtn --> SnapR[SnapshotSelections 依目前順序<br/>記錄勾選狀態 / 規格上下限]
    SnapR --> ReInitR[InitializeModelTestitem 不帶 desiredOrder<br/>回到程式預設順序]
    ReInitR --> RestoreR[RestoreSelections<br/>還原勾選狀態 / 規格上下限]
    RestoreR --> Bound

    Bound --> RestoreCfgBtn{按下 恢復排序 按鈕}
    RestoreCfgBtn --> CheckLs{Model.lsTestItems 是否有內容?}
    CheckLs -- 否：尚未匯入/匯出過 --> InfoMsg[跳出提示：目前沒有可用的設定檔排序記錄]
    InfoMsg --> Bound
    CheckLs -- 是 --> SnapC[SnapshotSelections 依目前順序<br/>記錄勾選狀態 / 規格上下限]
    SnapC --> ReInitC[InitializeModelTestitem<br/>帶入 Model.lsTestItems 的 TestId 順序<br/>warnOnMismatch = true]
    ReInitC --> MergeC[SampleTestItemOrderMerger.Merge<br/>對不上時跳出提醒 + 記錄 log]
    MergeC --> RestoreC[RestoreSelections<br/>還原勾選狀態 / 規格上下限]
    RestoreC --> Bound

    Bound --> Export{按下 ExportSampleTestConfigCommand}
    Export --> SaveOrder[Model.lsTestItems = Model.TestItems.ToList<br/>目前順序原樣存成可序列化清單]
    SaveOrder --> Serialize[序列化成 TOML 檔案]

    Import{按下 ImportSampleTestConfigCommand} --> Deserialize[反序列化 YAML 成 HmfInteractiveModel<br/>內含 lsTestItems]
    Deserialize --> ReInit2[InitializeModelTestitem<br/>帶入 lsTestItems 的 TestId 順序]
    ReInit2 --> Merge2[SampleTestItemOrderMerger.Merge]
    Merge2 --> Mismatch{設定檔與目前程式版本<br/>測試項目是否完全一致?}
    Mismatch -- 否：有新增/刪除/TestId對不上 --> Warn[盡量合併：<br/>找得到的依設定檔順序排<br/>新增的附加在最後<br/>刪除的忽略<br/>跳出提醒對話框 + 記錄 log]
    Mismatch -- 是 --> RestoreSel[依 lsTestItems 的 TestId<br/>還原 IsSelected / SpecMin / SpecMax]
    Warn --> RestoreSel
    RestoreSel --> Bound
```

## 重點說明

1. **順序的唯一真實來源**：使用者在畫面上拖曳後，`Model.TestItems` 這個 `ObservableCollection` 本身的順序就是當下的真實順序。任何會「重建」這個集合的流程（執行前、匯入設定檔），都必須把重建前的順序當作輸入，交給 `SampleTestItemOrderMerger.Merge` 重新套用，否則就會回到程式碼寫死的預設順序（這正是這次修正前的 bug）。
2. **Setup / Teardown 固定頭尾**：`AddSetupTeardownItems` 只在「執行當下」把 Init / Shutdown 動態插入到待執行清單的最前/最後，這兩個項目本身不在 `Model.TestItems`／匯出入的 `lsTestItems` 裡，因此排序功能完全不影響它們固定頭尾的行為。
3. **匯出入的對稱性**：`ExportConfig` 在匯出當下把 `Model.TestItems` 的目前順序存進 `lsTestItems`；`ImportYamlConfiguration` 匯入時把 `lsTestItems` 的順序當作期望順序餵給同一套 `Merge` 邏輯，和「執行前重建」共用同一個合併函式，行為一致。
4. **增減測試項目的相容性**：`Merge` 函式會分別回報「設定檔有但程式碼已移除」與「程式碼有但設定檔沒記錄」兩種不一致，匯入時會跳出提醒並寫 log，執行前重建（來源是程式碼自己）則不會觸發這個情境。
5. **手動恢復預設排序**：「恢復預設排序」按鈕走的是同一套 `SnapshotSelections`／`InitializeModelTestitem`／`RestoreSelections` 流程，差別只在於重建時**不帶**期望順序（`desiredOrderTestIds = null`），所以 `Merge` 會直接回傳程式碼定義的預設順序；勾選狀態與規格上下限則照常被還原，不會被重置。
6. **手動恢復設定檔排序**：「恢復排序」按鈕一樣走 `SnapshotSelections`／`InitializeModelTestitem`／`RestoreSelections` 流程，但期望順序改用 `Model.lsTestItems`（上次匯入或匯出時記下的順序），並開啟 `warnOnMismatch`，所以行為跟匯入設定檔時的排序處理完全一致（對不上會提醒＋記 log）；差別只在於不需要重新開檔案選擇對話框，直接用目前 Model 身上已經有的 `lsTestItems`。
