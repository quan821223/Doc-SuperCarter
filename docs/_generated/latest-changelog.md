### 最新版本：1.12.4 (2026-09-18)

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
