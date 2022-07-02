# Development Environment

- using vscodium with platformio extension

platformio.ini:

```
[env:ATtiny816]
platform = atmelmegaavr
board = ATtiny816
upload_speed = 115200
upload_flags =
    -d 
    tiny816
    -c
    /dev/ttyUSB1
    -b
    $UPLOAD_SPEED
upload_command = pyupdi $UPLOAD_FLAGS -f $SOURCE

monitor_port = /dev/ttyUSB2
monitor_speed = 9600
```