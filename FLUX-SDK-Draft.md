### Usage
To start controling your FLUX
```python
from fluxclient import FLUX
DEVICE_IP = "192.168.18.143"  # uuid
KEY = FLUX.get_or_create_default_key()

flux = FLUX(DEVICE_IP, KEY)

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

* control by coordinate
flux.move(X=None, Y=None, Z=None, speed=100, force=False, relative=False): move the tool head 
```python
# move to
flux.move(10, 20, 30)
>> flux.get_position()
(10, 20, 30)

flux.move(10, 20, 50, speed=800)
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
E(Extruding motor)
S(Scanning plate motor)
U(User expansion)
[image here]

```python
# use 'E', 'S', 'U' to control different motor
>> flux.get_position_motor('E')
0

# control motors just like using coordinate
flux.move_motor('E', 10)

# release or lock a motor
flux.lock_motor('E')
flux.releace_motor('E')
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

```python
flux.read()

```

* tool head
```python
flux.headinfo()  # return just like `maintain` -> `headinfo`
>> {"rt": [24.299999237060547], "version": "1.0.8", "module": "EXTRUDER", "tf": [0.0], "tt": [NaN], "status": "ok", "cmd": "headinfo", "id": "203236325346430100240001", "vendor": "FLUX .inc"}

>> {"version": "1.0.3", "module": "LASER", "cmd": "headinfo", "status": "ok", "id": "203236325346430100260004", "vendor": "FLUX .inc"}

>> {"status": "ok", "module": "N/A", "cmd": "headinfo"}
```
