###  Websocket API: 3d printing slicing api

* Location `ws://localhost:8000/ws/3dprint-slicing`  
將使用者操作後的stl檔案們切片，回傳gcode

通訊流程

####Step1: 上傳stl檔案

`upload [name] [stl file length]`

接收到來自 server 的 `{"status": "continue"}` 訊息後開始上傳 stl 的檔案內容，長度應為 [stl file length] bytes  

結束後 server 會再傳送 `{"status": "ok"}`

`set [name] [position_x] [position_y] [position_z] [rotation_x] [rotation_y] [rotation_z] [scale_x] [scale_y] [scale_z]`  

> 傳送模型在真實世界大小、位置，不可產生模型互相交集、或是超出列印範圍
position 為stl file 的外接box的中心點座標，單位為mm 以原盤正中心為 (0, 0, 0), 垂直原盤向上為z軸正向
* position_x : model x 座標
* position_y : model y 座標
* position_z : model z 座標  
> rotation 為三個軸向旋轉的徑度角，旋轉方向遵照右手定則，有效區間[-π, π]
* rotation_x : x軸rotation
* rotation_y : y軸rotation
* rotation_z : z軸rotation
* scale_x : 比例參數，stl file裡的座標值 * scale 為 單位為mm的模型大小
* scale_y : 比例參數，stl file裡的座標值 * scale 為 單位為mm的模型大小
* scale_z : 比例參數，stl file裡的座標值 * scale 為 單位為mm的模型大小
接收回應訊息 
```js
{"status": "ok"}
```

`delete [name]`  
delete某物件
成功後server回傳
```js
{"status": "ok"}
```

Step3: 開始切片

傳送 `upload_image [preview image length]`
設定preview 圖片
接收到來自 server 的 `{"status": "continue"}` 訊息後開始上傳 png 的檔案內容，長度應為 [preview image length] bytes  
成功後server回傳
```js
{"status": "ok"}
```

傳送 `go [name 1] [name 2] [name 3] ...` 
開始切片所列name的模型

計算過程中會收到
```js
{"status": "computing", "message": "[message]", "percentage": [計算百分比]}
```

計算完成後會接受到
```js
{status: "complete",length: [length], time: [time] ,filament_length:[filament_length]}
```
> * length: 為 g-code 總 bytes 數  
> * time: 列印所需時間，單位 sec
> * filament_length:所約filament長度，單位 mm

fluxghost 使用 binary 傳回 g-code 內容

若切片失敗會收到
```js
{status: "error", "error": "[error message] "}
```

所列name必須都有set過，否則會收到
```js
{status: "error", "error": "[name] not set yet"}
```

傳送 `get_path`  
server回傳最後一次切片之結果路徑資料
資料為text
格式如下:  
`type define at p(next)  `  

`[  
[  
{ "t": 0, "p": [0,0,0]},  
{ "t": 2, "p": [1,3,7]},  
{ "t": 1, "p": [2,2,6]},  
{ "t": 0, "p": [3,1,5]}  
],  
[  
{ "t": 0, "p": [0,0,0]},  
{ "t": 2, "p": [1,3,7]},  
{ "t": 1, "p": [2,2,6]},  
{ "t": 0, "p": [3,1,5]}  
]  
,...  
]  `

t定義  
0:infill  
1:perimeter  
2:support  
3:move  
4:skirt  

如果還沒切片過就call:  
return `{status:"error", error: "no path data to send"}`

#### Advanced Setting
`set_params [parameter] [value]`  
一次set一個參數，可多次call，如果沒設定過就會是default  
support parameter:
> * printSpeed("slow" or "fast")
> * material("pla")
> * raft(1 = on, 0 = off)
> * support(1 = on, 0 = off)
> * layerHeight (0.02 - 0.3 mm)
> * infill (0.0 ~ 1.0)
> * travelingSpeed (5 - 200 speed)
> * extrudingSpeed (5 - 200 speed)
> * temperature (160 - 250 C)

如欲使用預設值，可輸入下面指令  
`set_params [parameter] default`

如果資料正確，將會回送
```js
{status:"ok"}
```

如果設定有錯誤，將會回送
```js
{status:"error", error: "wrong parameter: [input key]"}
```

`advanced_setting [content]`
超級進階切片設定

如果資料正確，將會回送
```js
{status:"ok"}
```
如果設定有錯誤，將會回送
```js
{status:"error", error: "[error message]"}
```
