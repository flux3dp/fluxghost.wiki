###  Websocket API: upnp-config

* Location `ws://localhost:8080/ws/upnp-config`


### 連線流程

1. 用`upload_key`(RSA key內文)或`upload_password`(機器)提供密碼資訊給後端

2. 提供uuid，用`connect`與機器建立連線  
  _注意兩點_
  * 如果rsa key內容正確，就算提供錯誤password或無提供密碼也能成功建立連線  
  * 就算提供正確password，還是要提供rsa key  

3. 建立連線後可以  
  * `scan_wifi`： 列出機器搜尋的到的ssid
  * `add_key`：將建立連線時用的rsa key加入認識的key之中，此後可用此key連線
  * `config_network`：對機器wifi進行設定  
  * `set_name`：對機器名稱進行設定  
  * `set_password`：對機器密碼進行設定  

#### 設定連線用金鑰

* ➥ `upload_key -----BEGIN RSA PRIVATE KEY-----\n.......\n-----END RSA PRIVATE KEY-----`
* ⇠ `{"status": "ok"}`

* ➥ `upload_password [password]`
* ⇠ `{"status": "ok"}`

#### 連線至印表機

注意，如果未設定金鑰將會發生錯誤

* ➥ `connect uuid [data]`  
`connect 46314b30002f6c86d2b02c73dead910b`  
`connect 46314b30002f6c86d2b02c73dead910b {"ipaddr": "1.2.3.4"}`  
* ⇠ 
  * Success: `{"status": "ok"}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

#### 改變機器名稱

* ➥ `set_name [new name]`
* ⇠ 
  * Success: `{"status": "ok"}`

#### 改變機器密碼
* ➥ `set_password [old password] [new password]`  
* ⇠ 
  * Success: `{"status": "ok"}`  
  * Error: `{"status": "error", "error": "password changing fail"}`  

#### 把rsa key加入認證清單

* ➥ `add_key ([label])`
(label 為該key被使用者看到的名稱，可不給)

* ⇠ 
  * Success: `{"status": "ok"}`  

#### 取得 Wifi 清單

* ➥ `scan_wifi`
* ⇠ 
  * Success: `{"status": "ok", "wifi": [{security: 'WPA2-PSK’, ssid: 'FLUX-2.4’, rssi: [-100~0]}, … ]}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

#### 設定無線網路

##### 無密碼網路

* ➥ `config_network {"wifi_mode": "client", "ssid": "[SSID]", "security": "", "method": "dhcp"}`
* ⇠ 
  * Success: `{"status": "ok", "wifi": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

##### WEP 網路

* ➥ `config_network {"wifi_mode": "client", "ssid": "[SSID]", "security": "WEP", "wepkey": "[PASSWORD]", "method": "dhcp"}`
* ⇠ 
  * Success: `{"status": "ok", "wifi": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

##### WPA/WPA2 PSK 網路

* ➥ `config_network {"wifi_mode": "client", "ssid": "[SSID]", "security": "WPA-PSK"|"WPA2-PSK", "psk": "[PASSWORD]", "method": "dhcp"}`
* ⇠ 
  * Success: `{"status": "ok", "wifi": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

##### 使用者自行指定 IP 時在 dictionary 加入下列選項

`{"ip": "x.x.x.x", "mask": 24, "route": "y.y.y.y", "nameservers": ["z.z.z.z"]}`

並且將 `"method"="dhcp"` 改為 `"method"="static"`

##### AP 模式

將 `"wifi_mode": "client"` 改為 `"wifi_mode": "host"`

