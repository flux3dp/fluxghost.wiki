###  Websocket API: fcode api

* Location `ws://localhost:8000/ws/fcode-reader`  
parse fcode, 提供需要的資料

通訊流程

#### 上傳fcode檔案

`upload [fcode file length] ([-g/-g])`

接收成功後回傳（以便繼續上傳）
```
{"status": "continue"}
``` 
訊息後開始上傳 fcode 的檔案內容，長度應為 [fcode file length] bytes，結束後 server 會再傳送 
```
{"status": "ok"}
```

發生錯誤則會回傳
```
{"status": "error", "error": "File Broken"}
```

#### 預覽圖
`get_img`  
回傳fcode 內含之預覽圖片(png file)
首先回傳
```
{"status": "complete", "length": 123}
```
接下來傳長度為length的binary data~

發生錯誤則會回傳
```
{"status": "error", "error": "Nothing to send"}
```


#### meta data
`get_meta`  
回傳fcode 內含之meta data
```
{"status": "complete", "metadata": {"AUTHOR": "yen", "TIME_COST": "12830.98937299769", "CREATED_AT": "2015-10-30T15:12:44Z", "HEAD_TYPE": "laser", "FILAMENT_USED": "0.0,0.0,0.0"}}
```

發生錯誤則會回傳
```
{"status": "error", "error": "Nothing to send"}
```

### 噴頭移動預覽
`get_path`  
[check here](https://github.com/flux3dp/fluxghost/wiki/websocket-slicing#%E5%8F%96%E5%BE%97-gcode-%E5%88%97%E5%8D%B0%E8%B7%AF%E5%BE%91)

### 上傳圖片，改變fcode內含preview圖
`change_img [length]`  (圖片會被resize到640*640)

```
{"status": "continue"}
``` 
收到continue訊息後開始上傳圖片(png file)的檔案內容，長度應為 [length] bytes，結束後 server 會再傳送 
```
{"status": "ok"}
```


### get_fcode  
`get_fcode`
server回傳 
```
{"status": "complete", "length": [buffer length]}
```
錯誤訊息
```
{"status": "error", "error": "No fcode to send"}
```