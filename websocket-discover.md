###  Websocket API: discover

* Location `ws://localhost:8080/ws/discover`

discover 連接上後後端會在區域網路中搜尋印表機裝置

* Recv:
```js
// 搜尋到印表機後預設傳回內容 格式1 (找到印表機):
{
    // 機器是否有回應
    alive: [true/false],
    // 序號
    serial: "RLFPAPI7E8KXG64KG5NOWWY3T",
    // 32 碼 hex 字串
    uuid: "RLFPAPI7E8KXG64KG5NOSEE090WWY3T....",
    // 找到機器的來源: "lan", "cloud"
    source: "lan"|"cloud",
    // 裝置名稱
    name: "FLUX 3D Printer 1",
    // 硬體型號 (此內容格式未定)
    model: "flux3dp:1",
    // 設備是否有設定密碼
    password: false,

    // 最後狀態更新時間戳記
    st_ts: 123,
    // 噴頭種類
    head_module: "EXTRUDER"|"LASER"|"N/A"|"",
    // 列印進度 0.0 ~ 1.0
    st_prog: 0.2,
    // 機器狀態代碼 (Note 1)
    st_id: 16,
}
```

* Note 1: 機器狀態碼參考 [Device Status ID](https://github.com/flux3dp/fluxghost/wiki/Device-Status-ID)

#### 手動尋找裝置

```
{"cmd":"poke","ipaddr":"192.168.18.94"}
```