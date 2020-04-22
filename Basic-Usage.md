# Setting up the joystick
The first lines of our . ino file to include the library:

`#include <AlignedJoy.h>`



We will replace to xpin and yPin the respective pin numbers to which we have connected our joystick. The pins chosen must be of analog type.

`AlignedJoy joystick_1(0, 1);`

This library works only with analog joysticks, the pins chosen will then have to be analog.
We define the number of pins to which we have connected the signals of the two axes (x and y) of our joystick:

```
#define PIN_X   0  //(up  down)

#define PIN_Y   1  //(left  right)
```

Now we install our joystick creating a new object of the class:

`AlignedJoy joystick_1(PIN_X, PIN_Y);`

