### Usage
To start controling your FLUX
```python
from fluxclient import FLUX
DEVICE_IP = "192.168.18.143"
KEY = FLUX.get_or_create_default_key()

flux = FLUX(DEVICE_IP, KEY)
```

#### moving print head

* home
```python
flux.move('home')
```

* control by coordinate
```python
# move to
flux.move(10, 20, 30)  # move to (10, 20, 30)

# only move specified coordinate
flux.move(X=-10, Y=0)  # move to (-10, 0), z remain the same

# force flag: Instead of raising error, printhead will move to the maximum reachable point
flux.move(0, 0, 999)  # This will raise RuntimeError('Invalid Coordinate') since point(0, 0, 999) is out of range
flux.move(0, 0, 999, force=True)  # move to (0, 0, FLUX.Z_MAX)

# relative moving
flux.move(0, 0, 1, relative=True)  # lift z for 1mm
```

* control by motor
```python
flux.releace_motor()
flux.lock_motor()
flux.headinfo()  # return just like `maintain` -> `headinfo`
```

