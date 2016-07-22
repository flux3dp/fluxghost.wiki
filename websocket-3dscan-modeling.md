###  Websocket API: 3dscan-modeling

* Location `ws://localhost:8080/ws/3d-scan-modeling`

將由 3d-scan-contorl 產生的點雲資料進行建模運算

#### 指令集

* `upload [name] [point count L] [point count R]`: 上傳一組點雲資料

> * `[name]` 點雲名稱 (往後會以此名稱識別此組)
> * `[point count L]` 與 `[point count R]` 左邊點雲與右邊點雲數量
>
> 接收到來自 server 的 `continue` 訊息後開始上傳 binary 的點雲資料，長度應為 `24 * ([point count L] + [point count R])`
> 
> 完成上傳後 server 會再傳送 `{"status": "ok"}`
>
> 備註: [point count R] 為選擇性

* `subset [name] [out name] [parameter]`: 建立subset  
> 可視為 dump後 取出所需點雲子集 然後upload進 [out name]
> * `[name]` 母點雲名稱  
> * `[out name]` 新點雲名稱
> * `[parameter]` 可為 'left', 'right', 'both' 
> 完成後 server 會再傳送 `{"status": "ok"}`  
> 失敗：  
> * mode error:[mode], should be 'left', 'right' or ‘both’  
> * name error: [name_in] not upload yet  


* `set_params [key] [value]` :調整掃描參數  
目前支援：'NeighborhoodDistance', 'CloseBottom', 'CloseTop', 'SegmentationDistance', 'NoiseNeighbors'

> * `[name]` 為點雲名稱
> server 回傳 `{"status": "ok"}` 表示完成

* `import_file [name] [filetype] [file_length]`: 上傳一組點雲資料(從檔案)
> * `[name]` 點雲名稱 (往後會以此名稱識別此組)
> * `[filetype]` 檔案格式，目前僅支援 `pcd`
> 接收到來自 server 的 `continue` 訊息後開始上傳 binary 的點雲資料，長度應為 `file_length`
> 
> 完成上傳後 server 會再傳送 `{"status": "ok"}`

* `cut [in_name] [out_name] [mode] [direction] [value]`: 手動切割點雲

> * `[in_name]` 為欲操作點雲名稱
> * `[out_name]` 為經操作後點雲名稱
> * `[mode]` 對 'x', 'y', 'z' ,'r'(圓柱)做切割
> * `direction` True 表示>=, False <=
> * `[value]` 為切的座標值
>
> server 回傳 `{"status": "ok"}` 表示完成

* `delete_noise [in_name] [out_name] [c]`: 自動移除雜訊

> * `[in_name]` 為欲操作點雲名稱
> * `[out_name]` 為經操作後點雲名稱
> * `[c]` 係數-> default 0.3 (Standard deviation)
>
> server 回傳 `{"status": "ok"}` 表示完成


* `apply_transform [name_base] [x] [y] [z] [rx] [ry] [rz] [out_name]` 旋轉移動點雲

> * `[name_base]` 為要被轉換的點雲
> * `x, y, z` 為新的中心的位置
> * `rx, ry, rz` 為name_base三軸轉的角度(radius)
> * `[out_name]` 為存放結果的點雲
> server 回傳 `{"status": "ok"}` 表示完成


* `merge [name_base] [name_2] [out_name]` 手動合併點雲
> * `[name_base]` 為要被合併的點雲(基準點雲，不動)
> * `[name_2]` 為要合併上name_base的點雲
> * `[out_name]` 為存放結果的點雲
> server 回傳 `{"status": "ok"}` 表示完成


* `auto_alignment [name_base] [name_2] [out_name]` 自動合併點雲
> * `[name_base]` 為要被合併的點雲(基準點雲，不動)
> * `[name_2]` 為要合併上name_base的點雲
> * `[out_name]` 為存放結果的點雲，若合併失敗，out_name的內容則會為name_base  
> server 回傳 `{"status": "ok"}` 表示完成，`{status: "fail"}` 表示合併失敗，out_name的內容為name_base  

* `dump [name]` 倒出指定名稱的點雲，如果沒有 `[name]` 則為現在 modeling 的點雲資料
> server 回傳 `{"status": "continue", "left": [left], "right":[right]}` 其中 [left] [right] 表示左右的點數
>
> server 以 binary 傳送 points 資料，傳送完成後以 text 傳送 `{"status": "ok"}`

* `export [name] [file format]`: 輸出點雲 name 成檔案

> 支援的 file format="stl", "pcd"

> server 回傳 `{"status": "continue", "length":"[length]"}` 其中 [length] 表示為 stl 檔案長度
>
> server 以 binary 傳送 stl 資料，傳送完成後以 text 傳送 `{"status": "ok"}`


* `export_threading [name] [file format]`: 輸出點雲 name 成檔案(背景)

> 支援的 file format="stl", "pcd"

> server 回傳 `{"status": "ok", "collect_name":"[collect_name]"}` 其中 [collect_name] 表示為之後收回binary用的key

* `export_collect [collect_name]`: 回收之前想要export的 binary

還在運算的話  
> server 回傳 `{"status": "computing"}`
此時需主動再呼叫 `export_collect [collect_name]`

如果完成的話  
> server 回傳 `{"status": "continue", "length":"[length]"}` 其中 [length] 表示為 stl 檔案長度  
> server 主動以  binary 傳送 stl 資料  
> 結束後回傳 `{"status": "ok"}`  

key error  
> server 回傳 `{"status": "error", "error": "key error"}`
