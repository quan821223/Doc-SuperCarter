# 📦 CHANGELOG - TouchPad.Avalonia
> from AMSC
> 所有顯著變更都會記錄在此檔案中。  
> 本專案遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/) 版本規範。

---

## 🔖 [Unreleased]

---

## 🔖 [2.4.0] - 2026-08-25

**✨ 新增**

- `Settings > Playback` 新增 `Manual Frame Input`，可貼上有空格、無空格、單行或多行的 `FA ... 0D 0A` 封包，並依 Playback FPS 即時更新 Canvas 與已開啟錄製的 Finger State
- 手動多筆輸入遇到 REJECT 時會顯示原因並繼續播放後續有效封包；手動播放與檔案 Playback 互斥，既有 Stop 可中止手動播放

**♻️ 調整**

- Playback 預設路徑改為優先尋找 `data/新增 文字文件.txt`
- 觸控流程 idle timeout 後，下次收到新 frame 時會清除既有軌跡

**🎨 結構**

- 將 MainWindow 內的主要 Settings / Output 分頁拆成獨立 View，降低主視窗 XAML 複雜度

**🐞 修復**

- 修正 Playback `Browse` 按鈕的本機路徑處理
- 調整 `Output > Log` 顯示方式，使資訊更接近串口工具的顯示方式

**🧹 整理**

- `CHANGELOG.md` 文件更新
- `TouchPad-操作手冊.md` 文件更新
- 更新 `TouchPad-操作手冊-single.html` 單檔手冊
- 更新手冊截圖資源



## 🔖 [2.3.0] - 2026-08-19

**✨ 新增**

* `Output > Finger State` 外層新增水平與垂直 scrollbar，方便瀏覽圖表區塊
* `Output > Log` 的 Raw Fragments 與 Assembled Frames 清單明確顯示水平與垂直 scrollbar，長 hex / warning 訊息可左右捲動
* `Settings > Status` 的 Version 下方新增 `User Manual` 快捷連結，可開啟線上使用者手冊

**♻️ 調整**

* Finger State / Finger Count 停止錄製後的滑鼠滾輪改為 X 軸縮放；縮放中心為滑鼠所在位置，最小 10 samples、最大 2000 samples
* Finger State / Finger Count 停止錄製後改用滑鼠左鍵拖曳水平瀏覽歷史；錄製中不允許操作歷史視窗
* Finger State / Finger Count 數值變化改為 90 度階梯線，避免以斜線連接離散狀態
* FPS 圖表停止錄製後改為滾輪縮放時間軸、左鍵拖曳水平瀏覽；FPS 曲線仍維持原本連續線，不套用階梯線

**🐞 修復**

* 修正 Linux 退出 Canvas Full Screen 後可能遺失視窗外框 / 標題列的問題，退出時先還原 `WindowState` 再恢復 `SystemDecorations`，並延後一輪補套用
* 修正退出 Canvas Full Screen 後 Settings / Output 欄位仍被隱藏的問題，恢復 layout 前先更新 full screen 狀態



## 🔖 [2.2.0] - 2026-08-18

**✨ 新增**

* 啟動時自動建立執行檔同路徑下的 `data/` 資料夾，用於 Playback 錄製檔案
* `Settings > Playback` 新增 `Record Playback Data` toggle，可錄製 Serial live input 組包資料到 `data/record_yyyyMMdd_HHmmss.txt`
* 新增 Playback 錄製格式：`[timestamp] [sequence] [status] [raw data]`，timestamp 使用 ISO-8601 offset 格式，sequence 使用 `0x01~0xF0` 循環，status 為 `0=OK`、`1=WARN`、`2=REJECT`
* 錄製期間若兩筆資料間隔超過 50ms，會每 50ms 補一筆 `EMPTY` 時序列

**♻️ 調整**

* Playback loader 支援新錄製格式與舊版純 hex 格式；新格式會讀取最後的 Raw DATA 欄位，並同時接受有空格與無空格 hex
* 新格式中的 `REJECT` 會進入播放序列，播放到該筆時顯示 Activity 訊息，但不更新 Canvas / Finger State
* 開始錄製時若 Playback 正在播放會自動停止；Serial 未連線時不允許開始錄製



## 🔖 [2.1.0] - 2026-08-18

**✨ 新增**

* `Settings > Canvas` 新增 `Midas` group 與 `Centered Reference` toggle，可在 Driver Panel / Pure Canvas 顯示治具定位用中心參考圖層
* Midas 參考圖層會以 Target Size 矩形中心為圓心，顯示同心圓與紅色十字；預設啟用，內圈半徑 `20`、半徑間隔 `20`、圓圈數 `3`、線寬 `2`
* Midas 後門參數加入 `appsettings.json`：`IsMidasEnabled`、`MidasInnerRadius`、`MidasRadiusStep`、`MidasCircleCount`、`MidasStrokeThickness`、`MidasLineStyle`、`MidasOpacity`
* Canvas 設定新增 `Target Size` / `Source Size` 與座標模式選擇：`Normal (raw coordinates)` 維持原始座標、`Scale source to target` 依 Source Size 四捨五入縮放到 Target Size，設定套用後保存至 `appsettings.json`
* `Output > Finger State` 新增 Finger Count 圖表，顯示封包宣告的 fingerCount；fingerCount 大於 10 時會畫在 0 以下的 Error 線
* 新增 parser 自動化測試專案，覆蓋 fingerCount 異常仍採用、slot ID 不匹配、`FF FF` 座標保留、EOL 拒收與 DeclaredFingerCount 保留等規則
* 新增 `doc/Export-SingleHtml.ps1`，可透過 Pandoc 將操作手冊與 PNG、JPG、GIF 資源輸出為單一可攜式 HTML
* 新增 `doc/README-SingleHTML.md`，說明單檔 HTML 的產生方式、完整 Pandoc 指令與 GIF 注意事項

**♻️ 調整**

* 封包解析規則調整：header、長度、EOL 錯誤仍拒收；fingerCount 不一致、fingerCount > 10、slot ID 不匹配、座標為 `FF FF` 或超出 Target Size 改為 Warn 並保留有效封包，不再整包拒絕
* Canvas 兩種模式都改用 Target Size 邊界 clamp；座標超界時 Activity 與 NLog 會記錄 slot、fingerId、原始座標、縮放資訊、clamp 後座標與 target/source size
* Finger State 改為只依 slot 位置、fingerId 與 state 判斷，不再受座標值影響；slot ID 不匹配或 state=None 時該指顯示 NoTouch
* Playback 載入與播放時都會保留有效但帶 warning 的 frame，並在載入與播放當下各自記錄 warning
* `Output > Activity` 支援水平 scrollbar，長訊息不再被強制換行
* 發布腳本輸出改為版本化 publish 目錄與 zip：`TouchPad-v{version}-win-x64`、`TouchPad-v{version}-raspi-arm64`；zip 內含同名最外層資料夾
* Midas 同心圓線條為白色，`MidasLineStyle` 改用數字設定：`1=Solid`、`2=Dashed`、`3=Dotted`
* 以內嵌資源的 `doc/TouchPad-操作手冊-single.html` 取代依賴本機 VS Code 擴充套件與外部圖片路徑的舊版 HTML
* 更新根目錄 README 的文件索引與單一 HTML 匯出操作說明
* 將操作手冊適用版本更新為 `v2.1.0`


## 🔖 [2.0.0] - 2026-08-09

**✨ 新增**

* 新增完整的 TouchPad 操作手冊文件與相關圖片資源

**📝 文件**

* 更新 `doc/TouchPad-操作手冊.md` 與相關圖片文件

## 🔖 [1.2.0] - 2026-08-09

What's changed since 1.1.0

**✨ 新增**

* 新增多表頭封包支援：`FA 01 3F`、`FA 02 3F`、`FA 03 3F` 三種表頭皆視為觸控資料來源，合併解析輸出，不區分來源
* Finger State 十指圖表改為 Saleae 風格固定視窗呈現：X 軸改為封包次數（不再是時間），錄製中固定顯示最近 500 筆，超出視窗持續往前滑動；停止後可用滑鼠滾輪左右回捲瀏覽歷史，十指圖表同步移動
* 新增獨立的 FPS（封包速率）折線圖，與十指圖表完全獨立的錄製/停止/滾輪回捲機制，X 軸為實際時間（固定顯示最近 10 秒）
* Driver Panel / Pure Canvas 新增「快速存檔」功能：輸入檔名即可直接存進執行檔目錄下的 `img/` 資料夾，留空使用預設時間戳檔名、自動補 `.png`、同名自動加編號防止覆蓋
* Header bar 新增 `Open Img Folder`、`Open Log Folder` 快捷按鈕，並新增目前 Canvas 尺寸顯示（`寬 x 高`）
* `Output > Log` / `Activity` 新增手動 `Clear` 按鈕
* `Output > Log` 新增「Auto-scroll To Latest」除錯用開關（預設關閉，開啟後 Layer1/Layer2 才會自動捲到最新）
* 程式啟動時自動建立 `img/`（快速存檔）與 `logs/`（沿用既有）資料夾
* 同步更新 `doc/` 底下所有設計文件與操作手冊，涵蓋本次全部功能異動

**🐞 修復**

* 修正 `Output > Log` 分頁滑鼠滾輪在尚未有可回捲資料時會誤攔截，導致無法用滾輪捲動頁面找到下方內容的問題
* 修正 FPS 圖表滾輪事件因控制項未設定背景色、未被正確接住而誤觸發十指圖表平移的問題
* 修正十指圖表匯出 PNG 因未同步新版繪圖屬性（Timestamps/ViewWindow）而變成空白的迴歸問題
* 修正 `Output > Log` / `Activity` 大量資料下的自動捲動行為（智慧型 pin-to-bottom 判斷在高頻資料流下不穩定的問題，改為單純規則）

**♻️ 調整**

* `Output > Log` 的 Layer1/Layer2 資料清單移除固定筆數上限，改為無上限並搭配手動 `Clear` 按鈕；上方 Capture 開關語意調整為「是否寫入 UI 清單」的效能開關，而非顯示/隱藏
* `FingerStateChart` 繪圖邏輯改為只走訪目前可視窗範圍（±1 筆緩衝）內的樣本，避免長時間錄製後拖慢繪圖
* 執行檔更名：`AssemblyName` 由 `TouchPad.Avalonia` 改為 `TouchPad`，發布改用 .NET Single-File 模式（發布資料夾不再散落大量 `Avalonia.*.dll`），暫存匯出資料夾由 `%TEMP%\TouchPadAvalonia` 改為 `%TEMP%\TouchPad`
* 發布腳本（`publish-win-x64.ps1` / `publish-raspi-arm64.ps1`）輸出壓縮檔更名為 `TouchPad-*.zip`，並於發布前自動清空舊輸出資料夾
* 操作手冊檔名由 `doc/TouchPad.Avalonia-操作手冊.md` 改為 `doc/TouchPad-操作手冊.md`


## 🔖 [1.1.0] - 2026-08-06

What's changed since 1.0.0

**✨ 新增**

* 新增訊息發送功能（Send）：可切換 Hex/ASCII 模式，並支援 EOL 選項（None/CR/LF/CRLF）
* 新增通訊日誌雙層級顯示：Layer 1（原始封包片段）與 Layer 2（組裝後封包，含拒收原因），皆可獨立清除
* 新增封包驗證與拒收原因回報：fingerId 超出範圍(1~10)、fingerId 重複、fingerCount 宣告與實際解析不符、座標超出 Canvas 尺寸、CRLF 終止碼錯誤等情況，皆會標記原因並記錄於通訊日誌，不再被無聲丟棄
* 新增 Auto-scroll（自動捲動至最新）開關，套用於原始封包、組裝封包與活動紀錄三個列表
* 新增大量 UI 操作與屬性變更的稽核紀錄（BaudRate、Port 選擇、RX Toggle、翻轉/密度判斷模式、Playback FPS、Trail 寬度、Canvas 尺寸/旋轉、面板顯示/縮放、全螢幕切換、影像儲存等），皆記錄「舊值 -> 新值」並寫入活動日誌
* 新增以 NLog 為基礎的檔案日誌架構，UI 日誌與通訊日誌分開輸出至獨立檔案（app-*.log / comm-*.log）
* 新增駕駛模式面板（Driver Panel / Tesla Panel）相關 UI 調整與縮放/儲存影像功能
* 新增開發設計文件（doc/proposal.md、doc/detailed-design.md 及各模組設計文件、doc/progress.md）

**🐞 修復**

* 修正駕駛模式面板背景色顯示問題

**♻️ 調整**

* `ISerialPortService.FrameReceived` 事件改為 `FrameAssembled`，改傳遞包含原始 Hex、解析結果與拒收原因的 `FrameParseResult`，取代原本單純的 `TouchFrame`
* `PacketLogEntries` 型別由 `ObservableCollection<string>` 改為 `ObservableCollection<LogEntry>`，帶有時間戳記與等級，並移除原本固定 500 筆的手動裁切上限（改由 UI 擷取開關 `IsUiCaptureEnabled` 控制）
* 封包速率（PacketRate）計算方式由固定 1 秒視窗計數，改為以佇列為基礎的滑動視窗計算，數值更即時平滑
* `LogEntry` 新增 `Timestamp` 屬性
* `FileLogService` 改由 NLog 驅動寫檔，不再手動組字串寫入

## 🔖 [1.0.0] - 2026-05-01

**✨ 新增**

* 初始化 Avalonia MVVM 專案骨架（TouchPanel、SetPlatform、TouchSetUI 視圖、ViewModelBase、RelayCommand）
* 完成序列埠服務（SerialPortService）與埠掃描服務（PollingPortDiscoveryService / IPortDiscoveryService）
* 完成二進位封包解析器（BinaryFrameParser），支援觸控座標、手指狀態（Enter/Update/Leave）、Palm/Glove 類型解析
* 完成觸控視覺化畫布（TouchCanvas）與手指狀態圖表（FingerStateChart）
* 新增 Hex 封包回放載入器（HexPlaybackFileLoader），可離線重播已擷取的封包
* 新增 Windows 剪貼簿檔案拖放支援（WindowsClipboardFileDrop）
