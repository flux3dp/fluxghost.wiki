###  Websocket API: laser parser svg

* Location `ws://localhost:8000/ws/svg-laser-parser`

將 svg 轉換成列印指令並傳回

通訊流程

#### Step1: 上傳svg檔案
`upload [name] [svg file length]`
* 接收到來自 server 的 `{"status": "continue"}` 訊息後開始上傳 svg 的檔案內容，長度應為 [svg file length] bytes
* 完成上傳後 server 會再傳送 `{"status": "ok"}`
* 如果收到的svg中含有無法處理的東西，server會回傳warning  
ex: `{"status": "warning", "message" : "TEXT_TAG"}`
* 如果收到的svg中parse後，發現沒有可以雕刻的東西，server會回傳  
`{"status": "error", "error" : "EMPTY"}`
* 如果收到無法處理的svg，server回傳 `{"status": "error", "error": "SVG_BROKEN"}`

`get [name]`
* 接收經過處理，含有剛好大小的viewbox、無填滿、僅具有黑色邊框的svg 檔案，收到來自 server 的 `{"status": "continue", "length" : [length], "width": [width], "height": [height]}` 訊息後開始上傳 svg 的檔案內容，長度應為 [length] bytes, 還有svg的寬與高  

`compute [name] [width] [height] [position top left x] [position top left y] [position bottom right x] [position bottom right y] [rotate] [svg_length] [bitmap_w] [bitmap_h]`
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
> * [bitmap_w]: 預覽圖bitmap的width
> * [bitmap_h]: 預覽圖bitmap的height  
>  bitmap 理論上只有黑白兩色

* 接收到來自 server 的 `{"status": "continue"}` 訊息後開始依序上傳 svg和bitmap 的檔案內容，長度應為 [svg file length] + [bitmap_w * bitmap_h] bytes
* 接收回應訊息 `{"status": "ok"}`

影像上傳完成後可以選擇 重複 Step 2 步驟上傳另一張圖檔，後上傳的圖檔會在圖層的最上端，或是直接進入 Step 3

`set_params [key] [value]`  
* 支援的參數:  
> * [object_height]: 物體高度(會隨之調整雷射高度)，單位為mm  
> * [laser_speed]: laser移動速度，單位mm/s  
> * [power]: 強度大小 0.0 ~ 1.0
* 接收回應訊息 `{"status": "ok"}`

`meta_option [key] [value]`  
* 已定義的key:  
> * [HEAD_ERROR_LEVEL]: int, Head error level  
> * [CORRECTION]: Set correction, A=ALL, H=Do height only, N=No correction  
> * [FILAMENT_DETECT]: Set filament detect, only for extruder type. "Y", "N"  
> * [可插入自由字串]: [可插入自由字串]  
* 接收回應訊息 `{"status": "ok"}`

#### Step2: 計算 G-code

傳送 `go [name 1] [name 2] ... (-g/-f) ` 開始計算 G-code/ F-code  
最後一個參數若為`-g `or `-f` 則表示計算相對應的 g/f code  
若沒有，則預設計算fcode

* 在計算過程會接收到

```js
{"status": "computing", "message": "[message]", "percentage": [計算百分比]}
```


* 計算完成後會接受到

> ```js
{
    status: 'complete',
    length: 12345,
    time: [time is sec]
}
```
> * length 為 g-code 總 bytes 數
> * fluxghost 使用 binary 傳回 g-code 內容並且在傳送完成後中斷連線