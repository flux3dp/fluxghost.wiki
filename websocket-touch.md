###  Websocket API: discover

* Location `ws://localhost:8080/ws/touch`

嘗試與設備進行聯繫，所有請求為一去一回格式，在一個請求傳回結果之前請勿傳送另一個請求

* Send:
```js
// 檢測印表機是否可用 (注意: 當印表機已離線或序號錯誤時不會傳回任何訊息)
{
    action: "query",
    serial: "RLFPAPI7E8KXG64KG5NOWWY3T"  // 檢測設備序號
    password: ""                         // 非必要，當設備有密碼時可利用此組密碼獲得存取權限
}
```

* Recv:
```js
// 當送出機器檢測訊號後蒐集到的傳回訊息 1
{
    serial: "RLFPAPI7E8KXG64KG5NOWWY3T", // 序號
    has_response: true,                  // 設備是否有回應 (如為 false 以下欄位不會傳送
    reachable: true,                     // 設備網路是否正常，如果此欄位為 false 使用者無法使用此設備
    password: false,                     // 設備是否有設定密碼
    auth: true                           // 是否有存取權限 *如果設備沒有設定密碼，必須透過usb連線過才能存取印表機
                                         // 如果設備有密碼可提示使用者輸入密碼再重新發送 檢測印表機是否可用 請求
}
```