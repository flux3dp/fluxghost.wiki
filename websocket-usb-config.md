###  Websocket API: usb-config

* Location `ws://localhost:8080/ws/usb-config`


### 指令集

#### 列舉可用清單

* ➥ `list`
* ⇠ `{"status": "ok", "ports": ["PORT 1", "PORT 2" ... ]}`

#### 連線至印表機

* ➥ `connect [PORT]`
* ⇠ 
  * Success: `{"status": "ok", "serial": "XXX", "version": "[VER]", "name":
    "[name]", "model": "[model]", "password": [true|false]}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`


#### 設定/讀取印表機名稱

* ➥ `get name`
* ⇠ 
  * Success: `{"status": "ok", "name": "[name]"}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

* ➥ `set name [YOUR NAME]`
* ⇠ 
  * Success: `{"status": "ok", "name": "[name]"}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`


#### 設定密碼

* ➥ `set password [PASSWORD]`
* ⇠ 
  * Success: `{"status": "ok", "password": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`


#### 設定無線網路

##### 無密碼網路

* ➥ `set wlan0 {"ssid": "[SSID]", "security": ""}`
* ⇠ 
  * Success: `{"status": "ok", "wifi": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

##### WEP 網路

* ➥ `set wlan0 {"ssid": "[SSID]", "security": "WEP", "wepkey": "[PASSWORD]"}`
* ⇠ 
  * Success: `{"status": "ok", "wifi": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

##### WPA/WPA2 PSK 網路

* ➥ `set wlan0 {"ssid": "[SSID]", "security": "WPA-PSK"|"WPA2-PSK", "psk": "[PASSWORD]"}`
* ⇠ 
  * Success: `{"status": "ok", "wifi": true}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`

##### 使用者自行指定 IP 時在 dictionary 加入下列選項

`{"ip": "x.x.x.x", "mask": 24, "route": "y.y.y.y", "nameservers": ["z.z.z.z"]}`

#### 取得無線網路狀態

* ➥ `get wlan0`
* ⇠ 
  * Success: `{"status": "ok", "ssid": "[SSID]", "ip": "x.x.x.x"}`
  * Error: `{"status": "error", "error": "[ERROR_SYMBOL]"}`
