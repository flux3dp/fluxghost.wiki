###  Websocket API: 3d printing slicing api

* Location `ws://localhost:8000/ws/3dprint-slicing`  
將使用者操作後的stl檔案們切片，回傳gcode

通訊流程
#### 引擎切換、檢查
`check_engine [which] [path]`  
* which: 現在僅支援檢查`cura`
* path: engine位置, 可以為`default`
server回傳  

success:
```
{"status": "ok"}
```
fail:
```
{"status": "error", "error":errcode, "info": [錯誤訊息]}
```

| errorcode | meaning |
| ------------- |:-------------:|
| 1 | error during checking |
| 2 | cura version error   |
| 3 | path is not cura |
| 4 | path is not a exist file |

fatal:
```
`check_engine slic3r slic3r_path`)

{"status": "fatal", "error":5, "info": "slic3r check not supported"}
```

`change_engine [which] [path]`
* which: 可為 `slic3r` 或 `cura`
* path: engine位置, 可以為`default`

`change_engine slic3r default` 就是換回預設切片

server回傳
```
{"status": "ok"}
```

#### 上傳stl檔案

`upload [name] [stl file length] ([file type])`  
* file type: 檔案格式，目前支持`obj`, `stl`，不給的話是stl  

接收成功後回傳（以便繼續上傳）
```
{"status": "continue"}
``` 
訊息後開始上傳 stl 的檔案內容，長度應為 [stl file length] bytes，結束後 server 會再傳送 
```
{"status": "ok"}
```

#### 複製stl檔案

`duplicate [name_in] [name_out]`

成功  
```
{"status": "ok"}
```
失敗  
```
{"status": "error", "error": "[name_in] not exist"}
```

#### 設定模型位置、旋轉角度以及大小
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
```
{"status": "ok"}
```

#### 刪除物件(Mesh)
`delete [name]`  

delete某物件
成功後server回傳
```
{"status": "ok"}
```

#### 上傳 STL 預覽圖檔

`upload_image [preview image length]`

設定preview 圖片
接收到來自 server 的 
```
{"status": "continue"}
```
訊息後開始上傳 png 的檔案內容，長度應為 [preview image length] bytes  
成功後server回傳
```
{"status": "ok"}
```

#### 其餘meta data
`meta_option [key] [value]`  
* 已定義的key:  
> * [HEAD_ERROR_LEVEL]: int, Head error level  
> * [CORRECTION]: Set correction, A=ALL, H=Do height only, N=No correction  
> * [FILAMENT_DETECT]: Set filament detect, only for extruder type. "Y", "N"  
> * [可插入自由字串]: [可插入自由字串]  
* 接收回應訊息 `{"status": "ok"}`

#### 開始切片計算
如果要取得 gcode:
`go [name 1] [name 2] [name 3] ... g`  
如果要取得 fcode:
`go [name 1] [name 2] [name 3] ... f`

開始切片所列name的模型，計算過程中會收到
```
{
    "status": "computing", 
    "message": "[message]", 
    "percentage": [計算百分比]
}
```

計算完成後會接受到
```
{
    "status": "complete", 
    "length": [length], 
    "time": [time], 
    "filament_length": [filament_length]
}
```
> * length: 為 g-code 總 bytes 數  
> * time: 列印所需時間，單位 sec
> * filament_length:所約filament長度，單位 mm

fluxghost 使用 binary 傳回 g-code 內容

若切片失敗會收到
```
{
    "status": "error", 
    "error": "[error message]"
}
```

所列name必須都有set過，否則會收到
```
{
    "status": "error", 
    "error": "[name] not set yet"
}
```
#### 可停止的切片api
##### 開始切片
如果要取得 fcode:
`begin_slicing [name 1] [name 2] [name 3] ... g`  
如果要取得 fcode:
`begin_slicing [name 1] [name 2] [name 3] ... f`  

server 回傳```{"status": "ok"}```

##### 停止切片
NOTE: begin_slicing本身就會做 end_slicing，可不用重複傳  
`end_slicing`
server 回傳```{"status": "ok"}```

##### 查看切片狀態
`report_slicing`
回傳切片進度
計算中會收到
```
{
    "slice_status": "computing", 
    "message": "[message]", 
    "percentage": [計算百分比]
}
```

計算完成則會收到
```
{
    "slice_status": "complete", 
    "length": [length], 
    "time": [time], 
    "filament_length": [filament_length]
}
```
server 回傳```{"status": "ok"}```結束

##### 得到切出的fcode(gcode)  
`get_result`
server回傳binary，長度為[length]

#### 取得 GCODE 列印路徑

`get_path`

Type 定義  
  - 0: infill  
  - 1: perimeter  
  - 2: support  
  - 3: move  
  - 4: skirt  
  - 5: inner wall  
  - 6: brim  
  - 7: raft  
  - 8: skin (top and bottom solid layer)  

由於 line 是由兩個點定義出來的，此 line 的 type 將由結束點定義此 type  
用以下的例子來說，第一層有一條線，[0,0,0] 到 [1,3,7]，此 type 為 2 (support)


```
[
    [ // 第一層資料
        { // 第一層第一點資料
            "t": 0,       // type
            "p": [0,0,0] // point
        },
        { // 第一層第二點資料
            "t": 2,
            "p": [1,3,7]
        }
    ],
    [
        {
            "t": 0,
            "p": [0,0,0]
        },
        {
            "t": 2,
            "p": [1,3,7]
        }
    ],
    ...
]
```


如果還沒先執行切片指令，會產生以下的錯誤  
```
{
    "status":"error", 
    "error": "No path data to send"
}
```

#### Advanced Setting
`set_params [parameter] [value]` 

如欲使用預設值，可輸入下面指令  
`set_params [parameter] default`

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



如果資料正確，將會回送
```
{"status":"ok"}
```

如果設定有錯誤，將會回送
```
{
    "status":"error", 
    "error": "wrong parameter: [input key]"
}
```

#### 超級進階切片設定（直接設定ini）
`advanced_setting [content]`


如果資料正確，將會回送
```
{"status": "ok"}
```
如果設定有錯誤，將會回送
```
{
    "status": "error", 
    "error": "[error message]"
}
```

#### Errorcode
| errorcode | meaning | from which api |
| ------------- |:-------------:|:-------------:|
| 1 | error during checking | change_engine |
| 2 | cura version error   | change_engine |
| 3 | path is not cura | change_engine |
| 4 | path is not a exist file | change_engine |
| 5 | [error during slicing] | report_slicing |
| 6 | gcode area too big | report_slicing |
| 7 | [settings error] | advanced_setting |
| 8 | No result to send | get_result |
| 9 | No path data to send | get_path |
| 10 | [name] not upload yet | delete |
| 11 | wrong engine name:[name], should be "cura" or "slic3r" | change_engine |
| 12 | empty file | upload |
| 13 | [name] not exist | duplicate |
| 14 | [name] not upload yet | set | 
| 15 | File Broken / Parsing file fail | upload | 
| 16 | [Invalid slicing name] | begin_slicing | 
