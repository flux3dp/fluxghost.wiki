###  Websocket API: laser parser

* Location `ws://localhost:8080/ws/laser-parser`

將 bitmap 影像轉換成列印指令並傳回

通訊流程

Step1: 傳送影像參數 `width pixel,height pixel,ratio,material`

> * 範例: `800,600,1.1,WOOD`: 寬 800 pixel, 高 600 pixel, ratio 為 1.1，使用 WOOD 材質
> * Note: 欄位資料可能會再調整

Step2:

> * 請求成功
> ```js
{
    status: 'waitting_data'
}
```
> 進入 step 3 傳送 bitmap 內容
> * 請求成功失敗
> ```js
{
    status: 'fatal',
    error: 'XXX'
}
```
> 其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，錯誤信息傳送後 websocket 連線會立刻中斷

Step3: 使用 binary 將 bitmap 影像傳送到 fluxghost，每次 send 資料大小請 <= 4096 bytes

> 資料總 bytes 必定為 width pixel * height pixel，當傳送資料達到此長度後 fluxghost 即
> 會停止接收資料並且解算 g-code 內容，此時 server 會傳回
> ```js
{
    status: 'received'
}
```
> 表示正在解算內容

Step 4:

> 計算 G-code 並回報進度
> 接收格式
> ```js
{
    status: 'processing',
    prograss: 0.4, // 百分比, 0~1
}
```

Step 5:

> 接收訊息
> ```js
{
    status: 'complete',
    length: 12345
}
```
> length 為 g-code 總 bytes 數

Step 6:

> fluxghost 使用 binary 傳回 g-code 內容並且在傳送完成後中斷連線
