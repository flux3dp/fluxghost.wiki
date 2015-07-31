###  Websocket API: laser parser svg

* Location `ws://localhost:8000/ws/svg-laser-parser`

將 svg 轉換成列印指令並傳回

通訊流程

#### Step1: 傳送功能參數

功能參數分為使用 Preset 設定參數或工程模式二種，每個工作階段需指定其中一種模式

* 使用 Preset 設定參數: `0 [operation] [material]`

> 說明:
> 
> * `[operation]`: `0` 表示切割, `1` 表示單色燒結, `2` 表示多色燒結
> * `[material]`: 材料名稱，名稱對應表之後才會附上 (請先傳送任意字串)

* 工程模式: `1 [speed] [duty cycle]`

> 說明:
>
> * `[speed]` 移動速度
> * `[duty cycle]` 雷射強度

* 接收回應訊息

> * 請求成功
> ```js
{status: 'ok'}
```
>
> * 請求失敗
> ```js
{status: 'fatal', error: 'XXX'}
```
> 其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，錯誤信息傳送後 websocket 連線會立刻中斷

#### Step2: 上傳svg檔案
`upload [name] [svg file length]`
* 接收到來自 server 的 `{"status": "continue"}` 訊息後開始上傳 svg 的檔案內容，長度應為 [svg file length] bytes
* 完成上傳後 server 會再傳送 `{"status": "ok"}`

`get [name]`
* 接收經過處理，含有剛好大小的viewbox、無填滿、僅具有黑色邊框的svg 檔案，收到來自 server 的 `{"status": "continue", "length" : [length], "width": [width], "height": [height]}` 訊息後開始上傳 svg 的檔案內容，長度應為 [length] bytes, 還有svg的寬與高  

`compute [name] [width] [height] [position top left x] [position top left y] [position bottom right x] [position bottom right y] [rotate] [svg_length] [bitmap_length]`
* 傳送svg在真實世界大小、位置
> * [name]: name of svg file
> * [width]: svg真實寬度 (float, mm)
> * [height]: svg真實高度 (float, mm)  
以圓心為原點，右方為x軸正向、上方為y軸正向，傳送已經旋轉後的座標
> * [position top left x]: 實際空間左上角座標 X (float, mm)
> * [position top left y]: 實際空間左上角座標 Y (float, mm)
> * [position bottom right x]: 實際空間右下角座標 X (float, mm)
> * [position bottom right y]: 實際空間右下角座標 Y (float, mm)
> * [rotate]: 旋轉 (float, 逆時針旋轉徑度)
> * [svg_length]: svg檔案的長度
> * [bitmap_length]: 預覽圖bitmap的長度

* 接收到來自 server 的 `{"status": "continue"}` 訊息後開始依序上傳 svg和bitmap 的檔案內容，長度應為 [svg file length] + [bitmap_length] bytes
* 接收回應訊息 `{"status": "ok"}`

影像上傳完成後可以選擇 重複 Step 2 步驟上傳另一張圖檔，後上傳的圖檔會在圖層的最上端，或是直接進入 Step 3

`set_params [key] [value]`  
* 支援的參數：  
> * [object_height]: 物體高度(會隨之調整雷射高度)，單位為mm  
> * [laser_speed]: laser移動速度，單位mm/s  
> * [power]: 強度大小 0~100% 


#### Step3: 計算 G-code

傳送 `go [name 1] [name 2] ... ` 開始計算 G-code


* 在計算過程會接收到

> ```js
{
    status: 'processing',
    prograss: 0.4, // 百分比, 0~1
}
```

* 計算完成後會接受到

> ```js
{
    status: 'complete',
    length: 12345
}
```
> * length 為 g-code 總 bytes 數
> * fluxghost 使用 binary 傳回 g-code 內容並且在傳送完成後中斷連線