###  Websocket API: bitmap-laser-parser

* Location `ws://localhost:8000/ws/bitmap-laser-parser`

將 bitmap 影像轉換成列印指令並傳回

通訊流程

#### Step1: 上傳點陣圖

點陣圖內容一律為 256 色灰階圖，當參數設定為指定材料的 `切割` 或 `單色燒結` 時灰階圖只能有 0 / 255 兩種強度，小於 255 一律視為 0。當參數指定為材料的 `多色燒結` 時灰階強度會被自動重新轉換成材料適合的刻度 。`工程模式` 時，灰階強度即為雷射強度 (linear mapping)

* 傳送點陣圖: `upload [width pixel] [height pixel] [position top left x] [position top left y] [position bottom right x] [position bottom right y] [rotate] [threshold]`

> * [width pixel]: 點陣圖寬度 (int, pixel)
> * [height pixel]: 點陣圖高度 (int, pixel)  
以圓心為原點，右方為x軸正向、上方為y軸正向，傳送已經旋轉後的座標
> * [position top left x]: 實際空間左上角座標 X (float, mm)
> * [position top left y]: 實際空間左上角座標 Y (float, mm)
> * [position bottom right x]: 實際空間右下角座標 X (float, mm)
> * [position bottom right y]: 實際空間右下角座標 Y (float, mm)
> * [rotate]: 旋轉 (float, 逆時針旋轉徑度)
> * [threshold]: (0~255), pixel值 <= threshold 才會被鐳射雕刻
* 接收回應訊息

> * 請求成功
> ```js
{status: 'continue'}
```
> 收到 continue 後請使用 binary 將 bitmap 影像傳送到 fluxghost，每次 send 資料大小請 <= 4096 bytes
>
> * 請求失敗
> ```js
{status: 'fatal', error: 'XXX'}
```
> 其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，錯誤信息傳送後 websocket 連線會立刻中斷

* 傳送資料完成後會接收到

> * 上傳成功
> ```js
{status: 'accept'}
```
> 
> * 上傳失敗
> ```js
{status: 'fatal', error: 'XXX'}
```
> 其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，錯誤信息傳送後 websocket 連線會立刻中斷

影像上傳完成後可以選擇 重複 Step 2 步驟上傳另一張圖檔，後上傳的圖檔會在圖層的最上端，或是直接進入 Step 3

`clear_imgs `刪除已上傳的圖片
* 接收回應訊息 `{"status": "ok"}`


`set_params [key] [value]`  
* 支援的參數:  
> * [object_height]: 物體高度(會隨之調整雷射高度)，單位為mm  
> * [laser_speed]: laser移動速度，單位mm/s  
> * [power]: 強度大小 0.0 ~ 1.0  
> * [shading]: 0 全黑色, 1 灰階  
* 接收回應訊息 `{"status": "ok"}`

`meta_option [key] [value]`  
* 已定義的key:  
> * [HEAD_ERROR_LEVEL]: int, Head error level  
> * [CORRECTION]: Set correction, A=ALL, H=Do height only, N=No correction  
> * [FILAMENT_DETECT]: Set filament detect, only for extruder type. "Y", "N"  
> * [可插入自由字串]: [可插入自由字串]  
* 接收回應訊息 `{"status": "ok"}`

#### Step2: 計算 G-code
傳送 `go  (-g/-f) ` 開始計算 G-code/ F-code  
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
    length: 12345
}
```
> * length 為 g-code 總 bytes 數
> * fluxghost 使用 binary 傳回 g-code 內容並且在傳送完成後中斷連線