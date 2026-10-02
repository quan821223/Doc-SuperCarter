# TCP 連線管理

本章說明 SuperCarter 設備連線設定頁中的 TCP Client（TCP-C）與 TCP Server（TCP-S）兩種通訊類型。

## 通訊類型選擇

在設備連線設定頁（`DeviceSubView`）的下拉選單中，除了既有的 `COM`、`UDP` 之外，新增了：

- `TCPClient`：SuperCarter 作為 client，主動連線到遠端設備
- `TCPServer`：SuperCarter 作為 server，在本機監聽，等待設備連入

選擇後會切換對應的設定子畫面與連線行為。

## TCP Client（TCP-C）

適用於遠端設備本身是 TCP server 的情境。

設定欄位：

- 遠端 IP
- Port

啟用後，SuperCarter 會主動對目標 IP/Port 發起連線，預設連線逾時為 5 秒；逾時或連線失敗會記錄為連線失敗，並將該項目的勾選狀態還原。

## TCP Server（TCP-S）

適用於遠端設備本身是 TCP client、會主動連回 SuperCarter 的情境。

設定欄位：

- 本機網卡（可選擇特定網卡 IP，或選擇監聽所有網卡）
- 監聽 Port

啟用後，SuperCarter 會在指定網卡與 Port 上開始監聽，等待第一個連入的 client 作為該設備的連線來源，預設等待逾時為 30 秒。目前只接受單一 client，若需要支援多台設備同時連入，需另外評估擴充。

## 資料格式與收發機制

TCP-C／TCP-S 的收發資料行為與既有序列埠一致：

- 以 `0x0D 0x0A`（`\r\n`）作為一筆資料的結尾判斷
- 讀取逾時機制與序列埠相同

連線參數會儲存在設備的 `DeviceInfodata` 欄位，格式為：

```text
{IP 或監聽網卡}, {Port}
```

## 連線管理器

與序列埠相同，TCP 連線也是透過 `MultipleCommunicationManager` 統一管理：

- `TcpClientCommunicationHandler`
- `TcpServerCommunicationHandler`

兩者皆實作共用的 `ICommunicationToolHandle` 介面，因此上層的收送資料、查詢連線狀態等呼叫方式與序列埠、既有架構完全一致。

## 常見風險

- TCP-S 模式下若選錯監聽網卡，遠端設備可能無法連入
- 防火牆設定可能擋住監聽 Port 或對外連線
- TCP-S 目前僅接受第一個連入的 client，若有其他程式占用同一 Port 會導致監聽失敗
- 遠端設備若改變 IP（如 DHCP 環境），TCP-C 設定需同步更新
