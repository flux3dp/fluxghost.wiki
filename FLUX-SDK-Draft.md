### Usage
To start controling your FLUX
```python
from fluxclient import Delta

DEVICE_IP = "192.168.18.143"  # IP
DEVICE_IP = "423131420006084567e886dcfb7cc77f"  # uuid

KEY = Delta.get_or_create_default_key()

flux = Delta(DEVICE_IP, KEY)

flux.close()
```

#### moving tool head

* find out where tool head at  
flux.get_position(): return current position of tool head
```python
>> flux.get_position()
(0, 0, 280)
```

* home
flux.home(): home all axes
```python
flux.home()
>> flux.get_position()
(0, 0, 280)
```

* moving by coordinate
flux.move(X=None, Y=None, Z=None, e0=None, e1=None, s=None, speed=100, force=False, relative=False): move the tool head 
```python
# move to
flux.move(10, 20, 30)
>> flux.get_position()
(10, 20, 30)

flux.move(10, 20, 50, speed=800, e1=30)
>> flux.get_position()
(10, 20, 50)

# only move specified coordinate
flux.move(X=-10, Y=0)  
>> flux.get_position()
(-10, 0, 30)

# This will raise RuntimeError('Invalid Coordinate') since point(0, 0, -10) is out of range
flux.move(0, 0, -10)  

flux.move(0, 0, -10, force=True)  # toolhead will move to the maximum reachable point
>> flux.get_position()
(0, 0, 0)

# relative moving
>> flux.get_position()
(0, 0, 280)
flux.move(0, 0, -10, relative=True)  # lower z for 10 mm
>> flux.get_position()
(0, 0, 270)
```

* controlling motors  
There are 3 motors in FLUX  
    * E(Extruding motor)  
    * S(Scanning plate motor)  
    * U(User expansion)  
[image here]

* flux.get_position_motor(motor)
```python
# use 'E', 'S', 'U' to control different motor
>> flux.get_position_motor('E')
0
```

* flux.move_motor(motor, lengh, speed)
```python
# control motors just like using coordinate
flux.move_motor('E', 10, 200)

# release or lock a motor
flux.lock_motor('E')
flux.releace_motor('E')

flux.lock_motor('XYZ')
flux.releace_motor('XYZ')
```

#### other feature

* retrieve image from camera  
flux.get_image() return a pillow Image object
(Pillow: The friendly PIL fork: https://pillow.readthedocs.org/en/3.1.x/#)
```python
im = flux.get_image()
```

* controlling red laser
[image here]

```python
# use 'L', 'R' to control different motor
>> flux.get_position_laser('L')
False

# turn on or off laser
flux.turn_laser('L', True)  # turn on left laser
flux.turn_laser('R', False)  # turn off right laser
```

* controling expansion port  
[image here]

| Pin Number    | Function      |
| ------------: |:-------------:|
| 1 | 24V |
| 2 | digital pin(TX) |
| 3 | digital pin(RX) |
| 4 | GND             |
| 5 | digital pin|
| 6 | X |
| 7 | digital pin(PWM)|
| 8 | digital input|
| 9 | digital pin|
| 10| 3.3V|

use pin 2(TX), 3(RX) to communicate with your tool head  
```python

s = flux.get_serial()
s.write('hello')
s.readline()

```

by default pin 5, 7, 9 is used as a motor(U)
but you can enable single pin control

```python
flux.disable_motor('U')

s = flux.get_serial()
s.write(1)

```
#### control tool head
* tool head basic
controling official toolheads
flux.get_headinfo(): get the basic information about tool head
flux.get_headstatus(): get the current status of tool head
both return dict with data in it

```python

# No tool head connected
flux.get_headinfo()
>> {"module": "N/A"}
flux.get_headstatus()
>> {}

# print head
flux.get_headinfo()
>> {"version": "1.0.8", "module": "EXTRUDER", "id": "203236325346430100240001", "vendor": "FLUX .inc"}
flux.get_headstatus()
>> {"real temp": [24.8], "target_fan": [0.0], "tt":[nan]}
# {"rt": [24.299999237060547], "version": "1.0.8", "module": "EXTRUDER", "tf": [0.0], "tt": [NaN], "status": "ok", "cmd": "headinfo", "id": "203236325346430100240001", "vendor": "FLUX .inc"}

# laser head
flux.get_headinfo()
>> {"version": "1.0.3", "module": "LASER", "id":"203236325346430100260004", "vendor": "FLUX .inc"}

flux.get_headstatus()
>> {}
# {"version": "1.0.3", "module": "LASER", "cmd": "headinfo", "status": "ok", "id":"203236325346430100260004", "vendor": "FLUX .inc"}
```

* print head
set the temperature
```python
flux.set_temp(200)
```
set the fan speed
```python
flux.set_fan(0.9) # 0.0~1.0
```

* laser head
set the power
```python
flux.set_power(0.5)  # 0.0 ~ 1.0
```

will raise HeadError if using a wrong tool head
```python
RuntimeError('HeadError')
```

