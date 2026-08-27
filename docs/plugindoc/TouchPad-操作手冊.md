# TouchPad 操作手冊

## 文件資訊
- 軟體名稱：`TouchPad`
- 適用版本：`v2.4.0`
- 文件用途：說明軟體基本操作、畫布模式、Midas 定位參考、回放、手動 Frame 輸入、日誌、Finger State / FPS 圖表、匯出與觀察方式

## 1. 軟體用途

`TouchPad` 用於接收觸控封包資料，並以視覺化方式顯示觸控軌跡、接觸點與手指狀態，方便進行：

- 即時觸控觀察
- Driver Panel / Pure Canvas 顯示模式
- Midas 中心定位參考
- 疏密分布判讀
- Playback 文字檔回放與手動 Frame 輸入
- Finger State 狀態圖表與 FPS 觀測
- 通訊資料與操作紀錄的完整留存與回溯

**應用項目**:
- 五點功能檢測
- 輔助測試者於產品的功能性檢測
- 輔助產品功能檢測的視覺輸出
- 輔助RA實驗項目的測試結果視覺輸出


## 2. 介面總覽
程式主要分成三個區域：

- 上方：Header bar（連線 Port、目前 Target / Source / 座標模式、資料夾快捷按鈕）
- 左側：`Settings`
- 中間：畫布顯示區
- 右側：`Output`

建議先熟悉以下幾個主要分頁：


- `Settings`
  - `Connection`
  - `Playback`
  - `Canvas`
  - `Status`
- `Output`
  - `Finger State`
  - `Log`
  - `Activity`

![](./img/usermanual_img/主視窗全畫面.png)

---

## 3. 啟動後的預設狀態
- 中央畫面預設為 `Driver Panel`
- 左側顯示 `Settings`
- 右側顯示 `Output`
- `Output > Log` 的 Layer1/Layer2 資料寫入預設為關閉（Capture 開關）
- `Output > Finger State` 與 FPS 圖表的錄製預設為關閉
- 視窗標題與 `Settings > Status` 會顯示目前軟體版本
- 程式啟動時會自動在執行檔目錄下建立 `logs/`（若不存在）與 `img/`（若不存在）兩個資料夾

## 4. Header Bar
視窗最上方的工具列，除了標題外還提供：

- 目前選取的 Port 名稱
- 目前 Canvas 座標設定（格式 `Target 寬 x 高 | Source 寬 x 高 | 模式`，隨 `Settings > Canvas > Apply` 即時更新）
- `Settings`：切換左側面板顯示/隱藏
- `Log`：切換右側面板顯示/隱藏
- `Reset Layout`：還原左右面板預設寬度與顯示狀態
- `Canvas Full Screen`：中央畫布全螢幕（也可用 `F11` 切換、`Esc` 離開）
- `Open Img Folder`：開啟（不存在會先建立）執行檔目錄下的 `img/` 資料夾，也就是快速存檔圖片的位置
- `Open Log Folder`：開啟（不存在會先建立）執行檔目錄下的 `logs/` 資料夾

## 5. Connection
`Settings > Connection` 用於連線到實體裝置的序列埠。

### 可操作項目
- `Port`：選擇 COM Port
- `Baud`：輸入鮑率
- `Connect`：建立連線
- `Disconnect`：中斷連線
- `RX Toggle 1/2/3`：發送對應切換命令

### 操作步驟
1. 在 `Port` 選擇裝置對應的 COM Port。
2. 確認 `Baud` 是否正確。
3. 按下 `Connect`。
4. 連線成功後，可在 `Settings > Status` 看到 `Connected: True`。

### 說明
- 連線後，序列埠收到的所有原始資料、組好的封包、以及送出的每一筆資料，都會完整記錄到 `logs/comm-{日期}.log`，不受 `Output > Log` 畫面上的 Capture 開關影響。
- 連線、斷線、RX Toggle 等操作都會記錄到 `logs/app-{日期}.log` 與 `Output > Activity`。

![](./img/usermanual_img/UI_Setting_Connectioninterface.jpg)

---

## 6. Playback
`Settings > Playback` 用於讀取文字檔或貼上手動封包，重播先前的觸控資料。

### 功能說明
- `Browse`：選擇回放文字檔
- `Load`：載入目前路徑檔案
- `Play`：開始播放
- `Stop`：停止播放
- `Clear`：清空已載入回放資料
- `Playback FPS`：控制回放速度
- `Record Playback Data`：開始/停止錄製 live serial 組包資料，錄製檔放在執行檔同路徑的 `data/` 資料夾
- `Manual Frame Input > Hex Frames`：臨時貼上完整的 `FA ... 0D 0A` 封包
- `Manual Frame Input > Submit`：依目前 `Playback FPS` 播放手動輸入封包

### 使用方式
1. 按 `Browse` 選擇文字檔。
2. 確認 `Playback File` 路徑正確。
3. 按 `Load` 載入資料。
4. 畫面顯示 `Loaded ... frames` 後，按 `Play` 播放。
5. 若要錄製 live serial 資料，需先連線 Serial，再開啟 `Record Playback Data`；若 Playback 正在播放，開始錄製會自動停止播放。

### Manual Frame Input
1. 在 `Hex Frames` 貼上一筆或多筆完整封包；支援有空格、無空格、單行、多行及直接連續的格式。
2. 按 `Submit`，封包會依 `Playback FPS` 逐筆更新 Canvas，且保留原輸入文字與既有 Canvas 軌跡。
3. 若 `Output > Finger State > Recording` 已開啟，每個有效封包會追加一筆 Finger State；Recording 關閉時不追加。
4. REJECT 封包不更新 Canvas / Finger State，原因會顯示於 `Manual Frame Status` 與 Activity，後續有效封包仍會繼續播放。
5. 手動播放期間無法再次 Submit 或開始檔案 Playback；可使用既有 `Stop` 中止。

#### Manual Frame Input 格式規則
- 每筆封包固定 66 bytes，格式與接收封包相同：`FA | 01/02/03 | 3F | Finger Count | Contacts x10 | 0D | 0A`。
- 允許貼上空格、換行或連續 hex，例如 `FA 01 3F ... 0D 0A` 或 `FA013F...0D0A`。
- 若字元數不是完整 byte、含非十六進位字元，會直接拒絕提交並顯示錯誤。
- 若資料中混入有效表頭前的雜訊、封包長度不足或找不到 `FA 01/02/03 3F` 表頭，該段會列為 REJECT，仍會繼續解析後面的有效封包。

![](./img/usermanual_img/UI_Setting_Playback_interface_manualframeinput.jpg)

### 注意事項
- 播放前系統會先清除既有軌跡。
- `Playback File` 欄位為唯讀。
- 啟動時會優先尋找執行檔或上層目錄下 `data/新增 文字文件.txt` 作為預設回放檔；找不到時仍顯示相對路徑供使用者 Browse / Load。
- 回放載入時會解析封包；OK / WARN / REJECT / EMPTY record 都會保留在播放序列中。
- REJECT record 播放到該筆時會顯示 Activity 訊息，但不更新 Canvas / Finger State。
- EMPTY record 只保留時序位置，不更新 Canvas / Finger State。
- 錄製檔格式為 `[timestamp] [sequence] [status] [raw data]`，例如 `2026-08-18T14:30:01.123+08:00 0x01 0 FA 01 3F ... 0D 0A`。
- `sequence` 使用 `0x01~0xF0` 循環，`status` 為 `0=OK`、`1=WARN`、`2=REJECT`。
- 兩筆錄製資料間隔超過 50ms 時，每 50ms 補一筆 `EMPTY`，例如 `2026-08-18T14:30:01.173+08:00 0x02 0 EMPTY`。
- 目前播放節奏仍由 `Playback FPS` 控制；timestamp 主要供人工 debug 使用。

![](./img/usermanual_img/UI_Setting_Playback_interface.jpg)

---

## 7. Canvas
`Settings > Canvas` 用於控制畫布目標尺寸、座標轉換來源尺寸、軌跡呈現與匯出資料夾。

### 可操作項目
- `Target Size`
  - `Width`
  - `Height`
- `Source Size`
  - `Width`
  - `Height`
- `Coordinate Mode`
  - `Normal (raw coordinates)`
  - `Scale source to target`
  - `Apply`
- `Clear Trails`
- `Trail Width`
- `Density Judgment Mode`
- `Auto Clear Canvas On Idle`
- `Midas`
  - `Centered Reference`
- `Current Pixel`
- `Open Export Folder`

### 功能說明
#### Target Size
控制畫布目標尺寸，會影響：

- `Driver Panel` 的框體大小
- `Pure Canvas` 匯出圖片範圍
- Canvas 座標 clamp 的最大範圍：X 最大為 `Target Width - 1`，Y 最大為 `Target Height - 1`
- Header bar 上顯示的目前 Target / Source / Coordinate Mode

#### Source Size

表示觸控資料來源座標系的大小，預設 `8000 x 8000`。此設定只在 `Scale source to target` 模式參與座標轉換；`Normal (raw coordinates)` 模式會保留此設定但不參與計算。

Source Size 可輸入 `0~65534`；`0` 或 `1` 會在套用時自動修正為 `2`，超過 `65534` 不會套用並會回到上一個有效值。若 Source Size 小於或等於 Target Size，系統仍允許套用，但會在畫面提示、`Output > Activity` 與 `logs/app-*.log` 記錄 Warn。

#### Coordinate Mode


- **Normal (raw coordinates)**：直接使用封包原始座標，再 clamp 到 Target 邊界：
  - `targetMaxX = TargetWidth - 1`
  - `targetMaxY = TargetHeight - 1`
  - `drawX = clamp(rawX, 0, targetMaxX)`
  - `drawY = clamp(rawY, 0, targetMaxY)`
  

- **Scale source to target**：使用 `Source Size` 轉換到 `Target Size`，正常座標的計算公式如下，四捨五入採用 `AwayFromZero`，之後再 clamp 到 Target 邊界：
  - `sourceMaxX = SourceWidth - 1`
  - `sourceMaxY = SourceHeight - 1`
  - `targetMaxX = TargetWidth - 1`
  - `targetMaxY = TargetHeight - 1`
  - `scaledX = rawX * targetMaxX / sourceMaxX`
  - `scaledY = rawY * targetMaxY / sourceMaxY`
  - `drawX = clamp(round(scaledX), 0, targetMaxX)`
  - `drawY = clamp(round(scaledY), 0, targetMaxY)`
  - 
  若任一軸原始座標為 `FF FF`（65535），或該軸 `raw >= SourceSize`，程式不做比例換算，會直接將該軸座標設為對應的 Target 最大值。例如 X 軸會變成 `TargetWidth - 1`，Y 軸會變成 `TargetHeight - 1`。

> 座標超出 Source / Target 或被 clamp 時，系統會在 `Output > Activity` 與 NLog 顯示 slot、fingerId、原始座標、四捨五入前的 scale 值、clamp 後座標、Source Size、Target Size 與模式。這類資料仍視為有效封包，不會因座標超界而整包拒絕。


    

![](./img/usermanual_img/UI_Setting_Canvas_coordinatemapping.jpg)
> 從 8000 × 8000 參考空間 (Reference Space) 至 1920 × 1080 繪圖空間 (Drawing Space)


#### Clear Trails
清除目前畫面上的歷史軌跡。

#### Trail Width
調整一般模式下軌跡線寬。

#### Density Judgment Mode
切換成疏密判斷模式：

- 關閉時：維持一般畫線模式
- 開啟時：以點的方式呈現在 `Pure Canvas` 與 `Driver Panel`

此模式適合觀察：

- 軌跡分布密度
- 觸控點分散與集中情形
- 特定區域是否有堆積現象

![](./img/usermanual_img/UI_Setting_Canvas_DensityJudgmentMode_line.jpg)
> 一般線模式

![](./img/usermanual_img/UI_Setting_Canvas_DensityJudgmentMode_point.jpg)
> Density Judgment Mode 點模式

#### Auto Clear Canvas On Idle
當系統超過一段時間未收到新資料時，於下次新 frame 進入時清除畫布。

#### Midas
Midas 是治具定位用的中心參考圖層。開啟 `Centered Reference` 後，Driver Panel 與 Pure Canvas 會在 Target Size 矩形的重心位置顯示同心圓與紅色十字。

預設行為：

- 預設開啟：`IsMidasEnabled = true`
- 圓心：Target Size 中心，例如 `900 x 540` 會落在 `(449.5, 269.5)`
- 同心圓：3 個
- 內圈半徑：20 px
- 每圈半徑間隔：20 px
- 線寬：2 px
- 圓圈線色：白色
- 十字線色：紅色
- 線型：高密度虛線
- 軌跡圖層會畫在 Midas 上方

作者可透過 `appsettings.json` 調整後門參數：

| 參數 | 預設值 | 說明 |
| --- | --- | --- |
| `IsMidasEnabled` | `true` | 是否顯示 Midas 參考圖層 |
| `MidasInnerRadius` | `20` | 最內圈半徑 |
| `MidasRadiusStep` | `20` | 每一圈累加半徑 |
| `MidasCircleCount` | `3` | 同心圓數量 |
| `MidasStrokeThickness` | `2` | 同心圓與十字線寬 |
| `MidasLineStyle` | `2` | 線型：`1=Solid`、`2=Dashed`、`3=Dotted` |
| `MidasOpacity` | `2` | 透明度參數；繪圖時會限制在可用顯示範圍內 |

> Midas 只作為畫面定位參考，不會出現在 Save / Copy / Quick Save 的匯出圖片中。

#### Current Pixel
顯示目前滑鼠在畫布上的座標位置。

#### Open Export Folder
開啟系統用來存放「複製到剪貼簿」暫存圖片的資料夾（`%TEMP%\TouchPad`）。**注意：這個資料夾跟 Header bar 的 `Open Img Folder`（`img/`）不是同一個位置** —— 前者是複製到剪貼簿時的暫存檔，後者是「快速存檔」功能實際保存 PNG 的地方。

![](./img/usermanual_img/UI_Setting_Canvas_interface.jpg)

---

## 8. Status
`Settings > Status` 用於查看目前系統狀態。

### 顯示內容
- `Connected`
- `Packet FPS`
- `Idle (500ms)`
- `Playing`
- `Version`
- `User Manual`

### 用途
- 確認是否連線成功
- 觀察封包接收速率
- 判斷目前是否處於 idle 狀態
- 確認是否正在回放
- 確認目前軟體版本
- 開啟線上使用者手冊

![](./img/usermanual_img/UI_Setting_Status_interface.jpg)

---

## 9. 中央畫面模式
中央畫面有兩種顯示模式：

- `Driver Panel`
- `Pure Canvas`

### 9.1 Driver Panel
`Driver Panel` 為預設模式，用外框模擬面板顯示。

#### 主要操作
- `- / Reset / +`：縮放顯示
- 儲存圖片 icon：另存 PNG（跳出檔案對話框）
- 複製圖片 icon：複製圖片到剪貼簿
- 檔名輸入框 + `Save to img/`：直接以輸入的檔名快速存進 `img/` 資料夾

#### Quick Save 說明
- 留空時使用預設檔名 `{時間戳 yyMMdd_HHmmss}_TOUCHPAD_IMG.png`
- 沒打 `.png` 副檔名會自動補上
- 檔名含不合法字元會被替換成 `_`
- 同名檔案已存在時自動加 `(1)`、`(2)`… 編號，不會覆蓋

#### 說明
- 畫面縮放僅影響檢視，不影響匯出內容基準
- 適合模擬實際面板顯示效果

![](./img/usermanual_img/UI_DisplayMode_DriverPanel.jpg)

---

### 9.2 Pure Canvas
`Pure Canvas` 為純畫布模式，不顯示外框。

#### 主要操作
- `0,0 To Top-Left`：將原點對齊到左上角
- 儲存圖片 icon：另存 PNG
- 複製圖片 icon：複製圖片到剪貼簿
- 檔名輸入框 + `Save to img/`：直接以輸入的檔名快速存進 `img/` 資料夾（規則同 Driver Panel）

#### 說明
- 適合直接觀察原始軌跡與點位
- 匯出圖片大小以 `Settings > Canvas > Target Size` 為準

![](./img/usermanual_img/UI_DisplayMode_PureCanvas.jpg)

---

## 10. Output
右側 `Output` 用於查看分析結果與活動記錄，共有四個分頁：`Finger State`、`Log`、`Activity`。

### 10.1 Finger State
此分頁顯示十指觸控狀態圖表、Finger Count 圖表，以及一個獨立的 FPS（封包速率）圖表，皆採用類似邏輯分析儀（Saleae）的可縮放視窗呈現方式。

#### 十指圖表
- `Recording`（checkbox）：勾選開始錄製，取消勾選停止。
  - 勾選瞬間會清空之前錄製的資料，從頭開始累積。
  - 錄製中：固定追蹤最新資料，X 軸是封包次數，不是時間；錄製中不允許用滑鼠操作歷史視窗。
  - 停止後：畫面凍結在停止當下的位置；滑鼠滾輪會以游標所在 X 位置為中心縮放可視 samples（最小 10、最大 2000），左鍵按住左右拖曳可水平瀏覽歷史（十指圖表會同步一起移動）。
- 每個手指圖表旁的儲存圖片 / 複製圖片 icon：功能同 Driver Panel / Pure Canvas，匯出時會包含整段已錄製的歷史（不只是目前畫面上顯示的視窗）。
- Finger State 只依 slot 位置、fingerId 與 state 判斷，不受座標值影響。slot 位置與 fingerId 不匹配、或 state=None 時，該指樣本顯示為 NoTouch。
- Finger State 數值變化以 90 度階梯線呈現，不用斜線連接狀態切換點。

#### Finger Count 圖表
- 位於十指圖表下方左側，使用同一個 `Recording` checkbox，並與十指圖表同步套用滑鼠滾輪縮放與左鍵拖曳平移。
- 顯示封包宣告的 `fingerCount`，不是實際有效 contact 數量。
- 正常 Y 軸範圍為 0~10；若封包宣告 `fingerCount > 10`，該點會畫在 0 下方的 Error 線，同時保留有效 slot 的 Canvas / Finger State 更新。
- Finger Count 數值變化同樣以 90 度階梯線呈現。

#### FPS 圖表
- 位於十指圖表最下方，**完全獨立**於十指圖表：自己的 `FPS Recording` checkbox、自己的錄製/停止狀態、自己的視窗操作，彼此互不影響。
- X 軸是實際時間，錄製中固定顯示最近 10 秒。
- 停止後滑鼠滾輪會以游標所在 X 位置為中心縮放時間軸，左鍵按住左右拖曳可水平瀏覽歷史；沒有資料時滾輪同樣不會誤觸發。
- `FPS Recording` 勾選才會把封包速率樣本寫入圖表，取消勾選則停止寫入（但已錄製的資料仍保留，可回捲查看）。

#### 圖表用途
觀察各 finger 的：

- `Enter`
- `Update`
- `Leave`
- Type 變化（Standard / Palm / Glove）

以及封包速率隨時間的變化（FPS 圖表）。

![](./img/usermanual_img/UI_Output_FingerState.jpg)

#### 補充
- 匯出圖片使用固定規格輸出
- 匯出圖的線寬與畫面上即時顯示可不同
- 可用滑鼠滾輪縮放、左鍵拖曳回看歷史

---

### 10.2 Log
此分頁分成三層，由上到下依序是：

1. **Raw Fragments（第一層）**：序列埠每次讀取到的原始 bytes 片段（`>> hex`），含時間戳。這裡看到的是 stream 讀取片段，不一定等於組好的完整封包。
2. **Assembled Frames（第二層）**：組好的完整封包，含時間戳與方向標記：
   - `>> OK {hex}`：收到且驗證通過，已進入視覺化。
   - `>> WARN [原因] {hex}`：收到且結構可用，但存在 fingerCount 不一致、slot ID 不匹配或座標超界等異常；仍會進入視覺化中可用的部分。
   - `>> REJECT [原因] {hex}`：Header、長度或 EOL 驗證失敗，未進入視覺化。
   - `<< {hex}`：透過序列埠送出的資料（包含下方 Send 面板與 RX Toggle 按鈕觸發的送出）。
3. **Send（第三層）**：手動發送面板。
   - 文字輸入框：要發送的內容。
   - ASCII / Hex 切換開關：決定輸入內容如何轉成 bytes。Hex 模式支援有空格或無空格輸入。
   - EOL 下拉選單：None / CR / LF / CRLF，會附加在送出內容最後。
   - `Send` 按鈕：未連線時停用；送出失敗會記錄到 Activity。

#### 上方兩個 checkbox
- `Capture Live Data Into Layers 1 & 2`：控制**資料是否寫入這兩層清單**（效能開關），不是顯示/隱藏開關。取消勾選時，通訊資料仍會完整寫進 `logs/comm-{日期}.log`，只是不再更新畫面上的清單，避免高頻資料流拖慢 UI。
- `Auto-scroll To Latest`：**僅供 debug 使用，預設關閉**。勾選後 Layer1/Layer2 會持續自動捲到最新（打勾當下立即捲到底）；取消勾選則完全不自動捲動。

#### Clear 按鈕
`Clear Layers 1 & 2` 會同時清空第一、二層畫面上的清單（不影響 `comm-*.log` 檔案內容）。

#### 注意事項
- Layer1/Layer2 目前沒有筆數上限，只能用 `Clear Layers 1 & 2` 手動清除。
- Layer1/Layer2 提供水平與垂直 scrollbar；長 hex 或 warning 訊息可左右捲動查看完整內容。
- 這裡的清除只影響畫面顯示，通訊歷史記錄仍完整保留在 `logs/comm-*.log`。

![](./img/usermanual_img/UI_Output_log.jpg)

---

### 10.3 Activity
此分頁用於顯示操作與系統活動紀錄，每筆都含時間戳。

#### 常見紀錄內容
- 播放檔案載入成功/失敗
- 圖片複製/存檔行為
- 連線/斷線、RX Toggle
- Canvas / Playback / Finger State / FPS 等設定變更
- 封包 warning / reject 事件，含原始資料與原因；Activity 支援水平 scrollbar，長訊息可左右捲動查看完整內容
- 警告訊息

#### 行為
- 一律自動捲到最新（更新頻率較低，不需要額外開關）。
- 有獨立的 `Clear` 按鈕可清空畫面上的紀錄（不影響 `logs/app-*.log` 檔案內容）。

#### 用途
- 追蹤使用過程
- 確認功能是否有被觸發
- 協助除錯

![](./img/usermanual_img/UI_Output_Activity.jpg)

---

## 11. 圖片匯出與複製
本軟體支援多處圖片匯出與複製。

### 支援位置
- `Pure Canvas`
- `Driver Panel`
- `Finger State`（每個手指圖表）

### Save
`Save` 會跳出檔案儲存對話框，讓使用者自行選擇儲存位置與檔名。

### Copy
`Copy` 的行為依平台不同：

- Windows：優先複製為圖片，可直接貼到 Word / PowerPoint
- 非 Windows：保留 fallback 行為

### Quick Save（僅 Driver Panel / Pure Canvas）
在儲存/複製圖示旁邊的檔名輸入框輸入檔名，按 `Save to img/` 直接存進執行檔目錄下的 `img/` 資料夾：

- 留空使用預設檔名 `{yyMMdd_HHmmss}_TOUCHPAD_IMG.png`
- 自動補上 `.png` 副檔名
- 檔名含不合法字元自動替換成 `_`
- 同名檔案自動加 `(1)`、`(2)`… 編號，不覆蓋

### 資料夾
- `img/`（快速存檔位置）：Header bar 的 `Open Img Folder` 直接開啟。
- 剪貼簿複製流程使用的暫存資料夾：`Settings > Canvas > Open Export Folder` 開啟。
- `logs/`（通訊與操作日誌）：Header bar 的 `Open Log Folder` 直接開啟。

## 12. 封包格式參考（Send / Receive 位元組意義）
本節以視覺化方式整理協議格式，讓你快速對照 `Output > Log` 中的 hex 資料。

### 12.1 接收：Touch Frame（固定 66 bytes）

#### 12.1.1 封包結構一覽

```
FA | 01/02/03 | 3F | Finger Count | Contacts x10 | 0D | 0A
```

#### 12.1.2 主要欄位說明

| byte | 長度 | 欄位 | 說明 |
| --- | --- | --- | --- |
| 0 | 1 | Header 1 | 固定 `FA` |
| 1 | 1 | Header 2（來源） | `01` / `02` / `03`，代表資料來源或模式；三者皆視為觸控資料 |
| 2 | 1 | Header 3 | 固定 `3F` |
| 3 | 1 | Finger Count | 封包宣告的手指（contact）數量；與實際有效 contact 數量不符會記錄 Warn，但不會因此整包拒絕 |
| 4 ~ 63 | 60 | Contacts | 最多 10 組，每組 6 bytes。未使用欄位以 `0` 或 `fingerId=0` 填充 |
| 64 | 1 | Footer 1 | 固定 `0D`（CR） |
| 65 | 1 | Footer 2 | 固定 `0A`（LF） |

> 如果結尾不是 `0D 0A`，封包會被標記為 CRLF 錯誤並顯示為 `REJECT`，不進入 Canvas 或 Finger State。

#### 12.1.3 Contact 結構（每組 6 bytes）

| offset | 長度 | 欄位 | 說明 |
| --- | --- | --- | --- |
| +0 | 1 | Type | `01`=Palm、`02`=Glove、其他=Standard |
| +1 | 1 | Status | 高 4 bit：Finger ID；低 4 bit：State |
| +2 ~ +3 | 2 | X | 16-bit big-endian，`(byte[+2] << 8) | byte[+3]` |
| +4 ~ +5 | 2 | Y | 16-bit big-endian，`(byte[+4] << 8) | byte[+5]` |

##### Status 解碼

- Finger ID
  - `1~10`：有效手指 ID，但仍需符合 slot 位置；第 1 筆 slot 預期 fingerId=1，第 2 筆 slot 預期 fingerId=2，依此類推到第 10 筆
  - `0`：空欄位，跳過處理，不算異常
  - `11~15`：超出範圍，記錄 Warn；該 slot 不畫 Canvas，Finger State 顯示 NoTouch
- State
  - `01` = Enter（按下）
  - `02` = Update（移動中）
  - `03` = Leave（放開）
  - 其他 = None（該筆不納入 contact，也不列入 fingerCount 比對）

> 座標若為 `FF FF` 或超出 `Settings > Canvas > Target Size`，會記錄 Warn 並 clamp 到 Target 邊界繪製；不會因此整包 `REJECT`。Header、長度、EOL 錯誤仍會拒收。

### 12.2 發送：RX Toggle 指令（固定 5 bytes）

#### 12.2.1 封包結構一覽

```
FA | 57 | Toggle ID | 08 | State
```

#### 12.2.2 欄位說明

| byte | 長度 | 欄位 | 說明 |
| --- | --- | --- | --- |
| 0 | 1 | Header | 固定 `FA` |
| 1 | 1 | Command | 固定 `57` |
| 2 | 1 | Toggle ID | `01`=Toggle 1、`02`=Toggle 2、`03`=Toggle 3 |
| 3 | 1 | 固定值 | 固定 `08` |
| 4 | 1 | State | `01`=開啟、`00`=關閉 |

##### 範例

- 勾選 `Toggle 2`：`FA 57 02 08 01`
- 取消 `Toggle 2`：`FA 57 02 08 00`

### 12.3 發送：Log 第三層 Send 面板（自訂內容）

`Output > Log` 第三層的 Send 面板不是固定協議，而是使用者自行輸入的資料。以下是輸入轉換規則：

- **ASCII 模式**：文字以 UTF-8 編碼轉成 bytes
- **Hex 模式**：十六進位字串直接轉成 bytes，支援空格或無空格格式
- **EOL**：附加在內容尾端
  - `None`：不附加
  - `CR`：`0D`
  - `LF`：`0A`
  - `CRLF`：`0D 0A`

送出後的實際 bytes 會顯示在 `Output > Log` 第二層，並以 `<<` 開頭。

## 13. 建議操作流程
以下是一個典型使用流程：

1. 啟動程式。
2. 在 `Settings > Connection` 選擇 Port 與 Baud。
3. 按 `Connect`。
4. 先在 `Driver Panel` 觀察整體觸控分布。
5. 若要觀察疏密，打開 `Settings > Canvas > Density Judgment Mode`。
6. 若要分析單指狀態，開啟 `Output > Finger State` 的 `Recording`；若要同時觀察封包速率，另外開啟 `FPS Recording`。
7. 若要保存結果，使用 `Save`、`Copy` 或輸入檔名用 `Save to img/` 快速存檔。
8. 若要重播資料，至 `Settings > Playback` 載入文字檔。
9. 若只有單筆或少量封包需要驗證，可直接使用 `Settings > Playback > Manual Frame Input` 貼上 hex frame 後 Submit。
10. 若要檢查實際收發的通訊內容，到 `Output > Log`，需要時勾選 `Capture Live Data Into Layers 1 & 2`。

## 14. 常見情境
### 情境一：觀察一般觸控軌跡
- 使用 `Driver Panel` 或 `Pure Canvas`
- 關閉 `Density Judgment Mode`

### 情境二：觀察疏密分布
- 開啟 `Density Judgment Mode`
- 優先看 `Pure Canvas`

### 情境三：輸出報告圖
- 使用 `Save` 輸出 PNG，或直接在檔名欄位輸入名稱用 `Save to img/` 快速存檔
- 或在 Windows 上用 `Copy` 直接貼到 Word / PowerPoint

### 情境四：分析歷史資料
- 到 `Playback`
- 載入文字檔
- 按 `Play`

### 情境五：直接貼上封包測試
- 到 `Settings > Playback > Manual Frame Input`
- 在 `Hex Frames` 貼上一筆或多筆完整 `FA ... 0D 0A` 封包
- 設定需要的 `Playback FPS`
- 按 `Submit` 逐筆播放；若需要中止，按 `Stop`
- 若要同時記錄 Finger State，先到 `Output > Finger State` 勾選 `Recording`

### 情境六：確認封包是否符合預期格式
- 連線後到 `Output > Log`，勾選 `Capture Live Data Into Layers 1 & 2`
- 觀察 Layer2 是否出現 `WARN` 或 `REJECT`。`WARN` 代表封包仍可用但有異常；`REJECT` 代表 Header、長度或 EOL 等結構錯誤，封包未採用。
- 也可到 `Output > Activity` 查看對應的異常紀錄

### 情境七：手動送出測試指令
- 連線後到 `Output > Log` 第三層
- 輸入內容、選擇 ASCII 或 Hex、設定 EOL
- 按 `Send`，可在 Layer2 看到 `<<` 開頭的送出紀錄

### 情境八：長時間錄製後回顧歷史
- 在 `Output > Finger State` 開啟 `Recording`，錄製一段時間後取消勾選
- 用滑鼠滾輪縮放 X 軸，並用滑鼠左鍵按住左右拖曳，回顧任意時間點的十指狀態（十指與 Finger Count 同步）
- FPS 圖表可用同樣方式獨立縮放與拖曳回顧

## 15. 注意事項
- `Output > Log` Layer1 顯示的是 serial read 片段，不一定是完整封包；Layer2 才是組好的完整封包。
- `Capture Live Data Into Layers 1 & 2` 只影響畫面清單，不影響 `comm-*.log` 的完整記錄。
- `Auto-scroll To Latest` 僅供 debug，一般使用建議保持關閉以避免額外效能負擔。
- `Driver Panel` 縮放主要是檢視用途。
- `Pure Canvas` 匯出範圍依 `Target Size` 決定。
- `Finger State` 匯出使用固定規格，不完全跟著目前 UI 尺寸變動；匯出內容為整段錄製歷史，不只是目前畫面視窗。
- 十指圖表、Finger Count 與 FPS 圖表的縮放 / 拖曳回顧，只有在「已停止且已有錄製資料」時才會生效；錄製中固定追蹤最新資料。
- Header bar 的 `Open Img Folder`（`img/`）與 `Settings > Canvas > Open Export Folder`（剪貼簿暫存資料夾）是兩個不同位置，不要混淆。
- 若圖片複製後無法直接貼到其他軟體，請確認目前平台與剪貼簿支援情況。


