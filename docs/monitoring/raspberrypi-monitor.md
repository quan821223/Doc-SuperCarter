# 樹莓派監控

本章說明左側工具欄「樹莓派監控」頁籤的用途與設定方式（1.12.3 版新增）。

## 功能用途

當現場有一台樹莓派透過網路線連接，並在上面跑了內部監控用的網頁程式時（例如 `http://192.168.1.29:5000/`），可以直接在 SuperCarter 內開啟這個頁籤瀏覽，不需要另外切到瀏覽器視窗。

頁籤內嵌的是 WebView2 瀏覽器元件，行為跟一般瀏覽器分頁相同。

## 開啟方式

點擊左側工具欄最下方的「樹莓派監控」圖示，右側會出現對應頁籤並自動載入目前設定的網址。

## 設定 IP / Port

頁籤上方有兩顆按鈕：

- **齒輪圖示**：開啟「樹莓派監控設定」小視窗，可以輸入樹莓派的 IP 位址與 Port，按「儲存」後頁籤會立即改用新網址重新載入。設定值會寫回 `appsettings.json`，下次開啟程式仍會記得。
- **重新載入圖示**：手動重新整理目前頁面，遇到樹莓派剛開機、網頁還沒完全啟動時可以用這個重試。

預設值為 `192.168.1.29` / Port `5000`。

## 網路前置設定（必要）

**這個頁籤本質上就是一個瀏覽器，不會幫你處理電腦的網路設定。** 要連得上樹莓派，電腦這端還是需要先手動設定：

1. 用網路線把電腦跟樹莓派接起來。
2. 把該張網卡設定成跟樹莓派同網段，例如：
      - IP 位址：`192.168.1.30`
      - 子網路遮罩：`255.255.255.0`

建議做法是在該網卡上「加一組第二 IP」，而不是把原本的 IP 整個改掉——這樣同一張網卡可以同時保留原本的網路設定，又能連到樹莓派，之後不用每次切換。

如果不知道怎麼設定，可以直接點頁籤上的 **「?」求助按鈕**，會跳出教學視窗，內含逐步操作說明與截圖。

### 操作流程如下

#### 步驟 1：開啟網路連線清單
按下鍵盤 Win + R，輸入 ncpa.cpl，按 Enter。
![](./img_raspberrypi-monitor/raspberry_guidance_ncpa_cpl.png)

#### 步驟 2：找到接樹莓派的網卡

找到接上樹莓派網路線後顯示「已連線」的那張網卡（🚨通常跟你平常上網用的 Wi-Fi 或另一張網卡不同）

![](./img_raspberrypi-monitor/raspberry_guidance_connected.png)


#### 步驟 3：開啟內容 (Properties)

在那張網卡上按右鍵 → 內容 (Properties)。
![](./img_raspberrypi-monitor/raspberry_guidance_clickedproperties.png)

#### 步驟 4：開啟 TCP/IPv4 設定

在清單裡找到「網際網路通訊協定第 4 版 (TCP/IPv4)」，雙擊它。
![](./img_raspberrypi-monitor/raspberry_guidance_DoubleClickIPv4.png)

#### "步驟 5：開啟進階設定

 不論目前是「自動取得 IP 位址」還是已經手動填了 IP，都先點右下角的「進階 (Advanced...)」按鈕。
![](./img_raspberrypi-monitor/raspberry_guidance_ChangedIP.png)

#### 步驟 6：新增第二組 IP 位址

在「IP 位址」欄位按「新增 (Add...)」，輸入：
IP 位址：192.168.1.30 / 子網路遮罩： 255.255.255.0 按「新增」後，一路按確定關閉所有視窗即可。
![](./img_raspberrypi-monitor/raspberry_guidance_advence_add.png)
![](./img_raspberrypi-monitor/raspberry_guidance_enterIP.png)

#### 步驟 7：驗證是否設定成功

接上樹莓派後，打開命令提示字元（cmd），輸入 ping 192.168.1.29，能 ping 通就代表設定生效。
接著回到 SuperCarter 的樹莓派監控頁面，應該就能正常顯示畫面了。
![](./img_raspberrypi-monitor/raspberry_guidance_addip.png)


## 連線失敗時

如果畫面顯示「無法連線，請確認網路設定與樹莓派 IP/Port 是否正確」：

- 先確認網路線是否確實接上樹莓派
- 確認電腦網卡是否已依上面步驟設定好對應網段的 IP
- 確認樹莓派上的網頁服務是否已經啟動
- 確認齒輪視窗裡填的 IP/Port 是否正確

排除以上狀況後，可以按頁籤上的重新載入圖示再試一次。
