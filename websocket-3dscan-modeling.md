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
> 完成上傳後 server 會再傳送 `ok`
>
> 備註: [point count R] 為選擇性

* `base [name]` 指定一組點雲作為原始點雲資料 (在呼叫 merge 與 export 前必要)，不能重複呼叫

> * `[name]` 為點雲名稱
> server 回傳 `ok` 表示完成

* `cut [name] [mode] [direction] [value]`: 剪裁畫面 

> * `[name]` 為點雲名稱
> * `[mode]` 對 'x', 'y', 'z' ,'r'(圓柱)做切割
> * `direction` True 表示>=, False <=
> * `[value]` 為切的座標值
>
> server 回傳 `ok` 表示完成

* `delete_noise [name] [c]`: 移除雜訊

> * `[name]` 為點雲名稱
> * `[c]` 係數
>
> server 回傳 `ok` 表示完成

* `merge [name] [x1, x2, y1, y2]` 合併點雲

> * `[name]` 為要合併的點雲
> * `[x1, x2, y1, y2]` 為合併用矩陣
>
> server 回傳 `ok` 表示完成，`merge_error` 表示合併失敗

* `dump [name]` 倒出指定名稱的點雲，如果沒有 `[name]` 則為現在 modeling 的點雲資料

> server 回傳 `continue [point count]` 其中 [point count] 表示為點數
>
> server 以 binary 傳送 points 資料，傳送完成後以 text 傳送 `ok`

* `export`: 輸出成 stl 檔案

> server 回傳 `continue [length]` 其中 [length] 表示為 stl 檔案長度
>
> server 以 binary 傳送 stl 資料，傳送完成後以 text 傳送 `ok`