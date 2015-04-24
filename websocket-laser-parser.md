###  Websocket API: laser parser

* Location `ws://localhost:8080/ws/laser-parser`

將 bitmap 影像轉換成 G-Code 並傳回

通訊流程

Step1: 傳送影像參數 `width pixel,height pixel,ratio,material`

> * 範例: `800,600,1.1,WOOD`: 寬 800 pixel, 高 600 pixel, ratio 為 1.1，使用 WOOD 材質
> * Note: 欄位資料可能會再調整

Step2:

> * 當接受到 `continue`，請進入 step 3 傳送 bitmap 內容
> * 當接受到 `error XXX`，其中 XXX 為錯誤細節(目前未定：前端目前可先直接將 XXX 做為錯誤描述)，websocket 連線會立刻中斷

Step3: 使用 binary 將 bitmap 影像傳送到 fluxghost

> 資料總 bytes 必定為 width pixel * height pixel，當傳送資料達到此長度後 fluxghost 即
> 會停止接收資料並且解算 g-code 內容，此時 server 會傳回 `ok` 表示正在解算內容


Step 4:

> 此為預留規格，在計算 g-code 時可能可以提供計算進度，目前不會時作此功能

Step 5:

> 解算完成後 fluxghost 會傳回 `1` 或 `1.0` (請先將傳回文字轉換成數字判斷是否等於數字型別的 1)
>
> 接著 fluxghost 會傳回 g-code 總大小格式為 `length 12345`，其中 12345 為 g-code 總 bytes 數

Step 6:

> fluxghost 使用 binary 傳回 g-code 內容並且在傳送完成後中斷連線
