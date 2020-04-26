Arduino offers a very simple way to read analog values (see https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/).
Interfacing a joystick with Arduino is a breeze, but then why use this library?

Not all joysticks have similar values for their respective axes and there is no default offset, such as the PSP1000 joystick, the joystick of a remote control for dynamic modeling etc.
What if for our application we need to move something on x and y with the same rate?

It is not always enough to make a map and a constrain because when x and y will have the same angle we will not have the same values.

Aligend Joystick, as the name suggests, offers a reading of the axis values (x/y) of each joystick installed in an aligned way. With the axes having the same angle we will get reading values very close to each other.
To make this happen you must first calibrate the joystick.

# Calibration procedure
Calibration procedure involves the acquisition of the values of the axes at rest (joystick at the center) and the acquisition of the values of the axes at the extreme points (minimum and maximum). It can therefore be defined that calibration is divided into two phases; the methods are:

```C++
void middleCalibration(uint16_t timeOfCal);
bool axesCalibration(uint16_t timeOfCal);
```

It’s essential to respect the order of the two phases, never the other way around.
Basically, to calibrate the extreme points of each axis it is first necessary to know the central position.

Splitting the calibration into two stages leaves the developer free to choose the mode and time you want between one calibration and the other.

What is meant by mode?

Modality means the way the calibration procedure is handled. If your application allows the user to re-calibrate the joystick you will need to offer a calibration wizard. Or the procedure will be performed only once by the developer. This wizard can be done in many different ways, through a display, through the serial, using hardware like buttons and more.
The calibrated points can be saved in eeprom (re-calibration by user) or set by the developer (permanent calibration).

Below is a complete example to calibrate a joystick with a wizard on the serial:

```C++
/*
 * This sample sketch allows you to read and display through the serial
 * print the calibrated values of the joystick.
*/

// INCLUDE LIBRARY
#include <AlignedJoy.h>

// PINs DEFINITION
// joystick 1
#define PIN_JOY1_X   0  //(up  down)
#define PIN_JOY1_Y   1  //(left  right)

// TIMERs DEFINITION
// joystick calibration
#define TIME_CAL_1 2000
#define TIME_CAL_2 3000

// CLASS CONSTRUCTOR
// new joystick object
AlignedJoy joystick_1(PIN_JOY1_X, PIN_JOY1_Y);

void setup() {
  
 // SERIAL INITIALIZE
 Serial.begin(9600);
 while(!Serial){}

 // JOYSTICK CALIBRATION
 /*
  * Start the joystick calibration in the center position. Use this method only if the calibration of the axles is desired (axesCalibration).
  */
 // CALIBRATION 1
 Serial.print("Center Joystick Calibration \n\nLeave the joystick in the centre position during the calibration\ntime which is set to ");
 Serial.print(TIME_CAL_1);
 Serial.println(" milliseconds.");
 delay(5000);
 Serial.println("Calibration started!");
 delay(500);
 /*
  * for calibrate the joystick center point use "centerCalibration" method; objectname.centerCalibration(uint16_t timeOfCal).
  * "timeOfCal" is the calibration time in milliseconds
  */
 joystick_1.middleCalibration(TIME_CAL_1);
 Serial.println("Joystick Centered!");
 delay(2000);
 
 // CALIBRATION 2
  /*
  * Calibration of the axes at the extreme points (min end max for each axis).
  * It is recommended to rotate the joystick in a circular way along its circumference throughout
  * the calibration time.
  */
 Serial.print("Start axes Calibration \n\nRotate the joystick in a circular way along its circumference\nthroughout the calibration time (");
 Serial.print(TIME_CAL_2);
 Serial.println(" milliseconds).");
 delay(5000);
 Serial.println("Calibration started!");
 delay(500);
 /*
  * for calibrate the joystick axes points use "axesCalibration" method (bool type); objectname.axesCalibration(uint16_t timeOfCal).
  * "timeOfCal" is the calibration time in milliseconds.
  */
 if(joystick_1.axesCalibration(TIME_CAL_2))
 {
  Serial.println("Calibration succesfully!!");
 }
 else
 {
  Serial.println("Calibration failed!!");
 }

  // Print all points calibrated
  /*
   * You can use these values to save them to eeprom memory. In this way you will avoid requiring the joystick calibration at each boot time.
   * To set the parameters read by eeprom you have to use the "setCalibratedPoint" method.
   * If your project does not require the re-calibration of the joystick then you can make a sketch like this only to display the calibrated
   * values to set them in the final project using the "setCalibratedPoint" method.
   * To get the calibrated point values use getCalibratedPoint(axis_t axis, point_t point).
   * The parameters: the labels of the "axis_t" shall be X and Y; the labels of "point_t" is MIN, MID and MAX.
   */
  Serial.print("X min -> ");
  Serial.print(joystick_1.getCalibratedPoint(X, MIN));
  Serial.print(" | center ->  ");
  Serial.print(joystick_1.getCalibratedPoint(X, MID));
  Serial.print(" | max -> ");
  Serial.println(joystick_1.getCalibratedPoint(X, MAX));
  Serial.print("Y min -> ");
  Serial.print(joystick_1.getCalibratedPoint(Y, MIN));
  Serial.print(" | center ->  ");
  Serial.print(joystick_1.getCalibratedPoint(Y, MID));
  Serial.print(" | max -> ");
  Serial.println(joystick_1.getCalibratedPoint(Y, MAX));
}

void loop() {
 /* 
  *  for read axis value use "read" method; objectname.read(axis_t axis).
  *  The parameters: the labels of the "axis_t" shall be X and Y
  */
  
 // print joystick axes value
 Serial.print("joystick_1 X -> ");
 Serial.print(joystick_1.read(X));
 Serial.print(" | Y -> ");
 Serial.println(joystick_1.read(Y));
 delay(500);
 
}
```

## Code Analysis
How to set pins, install the joystick and read the axis values we have already seen in the [Basic Usage](https://github.com/PalladinoMarco/AlignedJoystick/wiki/Basic-Usage). We now turn to the calibration procedure.

In-depth analysis of calibration methods:

```C++
void middleCalibration(uint16_t timeOfCal);
```

It is of void type and has as parameter `uint16_t timeOfCal` the time in milliseconds of the duration of the calibration, that is how much time will have to pass from when the call to the procedure is carried out to when this will finish setting the value of the central point. During this period the joystick must remain at rest.

```C++
bool axesCalibration(uint16_t timeOfCal);
```
For the parameter `uint16_t timeOfCal` the above description applies. Time refers to the calibration of both axes because they are calibrated simultaneously and not individually. Always remember that time must be in milliseconds.

This method is bolean, if the calibration procedure is successful it will be true otherwise it will be false. This allows us to give feedback to the user.

The errors for which the calibration failed were not defined because the user side results in a single error; There was no deflection of the joystick or it was not enough. For completeness, calibration fails if:
* The calibration of the central point was omitted (development error).
* The excursion between the minimum and the maximum is less than the minimum travel.

Where is the minimum travel defined?

Excellent observation! The minimum travel is defined within the file "Alignedjoy. h" in the constant `AXIS_TRAVEL`. By default its value is set to 550 and is intended as a total excursion between minimum and maximum. If you want to change this value it will be enough to redefine this constant in your sketch and the value will be overwritten.

```C++
#define AXIS_TRAVEL 300
```
Now the minimum excursion is worth 300.

The calibration times:

```C++
// TIMERs DEFINITION
// joystick calibration
#define TIME_CAL_1 2000  // 2 sec.
#define TIME_CAL_2 3000  // 3 sec.
```

Here we have defined the calibration times in ms. `TIME_CAL_1` for calibration of the central point, `TIME_CAL_2` for calibration of the extreme points.