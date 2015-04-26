###  Websocket API: discover

* Location `ws://localhost:8080/ws/discover`

discover 連接上後後端會在區域網路中搜尋印表機裝置

* Send: 傳送純文字 `aggressive` 後會暫時提高搜尋頻率約 30 秒

* Recv:
```js
// 搜尋到印表機後預設傳回內容 格式1 (找到印表機):
{
    serial: "RLFPAPI7E8KXG64KG5NOWWY3T", // 序號
    name: "FLUX 3D Printer 1",           // 印表機名稱
    model: "flux3dp:1",                  // 硬體型號 (此內容格式未定)
    password: false,                     // 設備是否有設定密碼
    from_lan: true,                      // 機器是否在 lan 中找到
    from_cloud: false,                   // 機器是否在雲端中找到
    from_usb: true                       // 機器是否在 usb 連線中找到
}
// 搜尋到印表機後預設傳回內容 格式2 (印表機離線):
{
    serial: "RLFPAPI7E8KXG64KG5NOWWY3T", // 序號
    disappear: true                      // 此序號設備已經離線
}
```
