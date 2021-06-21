## Wiring guidance
TheOiler uses the arduino Uno as its platform. It connects to motors to drive pumps, detects output from those pumps via signals from an external sensor such as a Photo Interrupter, it can generate an Alert signal if oiling is taking too long and can receive signals from the machine being oiled to indicate it has power and also if it is performing work. The following outlines which arduino Pins are available for such connectivity. The arduino Uno has 20 possible digital pins D0 - D19, see the following [Uno official documentation](https://content.arduino.cc/assets/Pinout-UNOrev3_latest.pdf) of where these can be found .
### Motors
The system currently supports either 4 pin stepper driver/motors or a 1 pin relay.<br>
Use digital pins for the output signals from the arduino to motor(s).<br>
### External sensors monitoring motors
Use any unused digital pins for the inputs from a Photo Interrupter style device.<br>
### Inputs from the machine being oiled
Use free digital pins for the two optional inputs from the machine being oiled.<br>
### Alert signal
Use any unused digital pin
## Software Configuration
There are several ways the functionality of the the Oiler system can be changed / tweaked as follows:

## TargetMachine
TheMachine represents the target machine being oiled. It is optional and does not need to be used. When in use it captures signals on two pins, one pin is used to determine work done (in a lathe example this is used to indicate complete spindle revolutions using the ouput from a rotary encoder), the other pin is used to determine time the TargetMachine is powered on. The second is a less sophisticated version of the first and it is not necessary to implement both.

There are functions to set whether these input pins are used in INPUT or INPUT_PULLUP mode, please see the [API documentation](https://github.com/naylom/OilerLib/wiki/Library-Usage).

## OilerLib
The Oiler controls motors and optionally an alert pin. It also reads a sensor per motor to detect work done.<br> There are functions to set the mode of the motor sensors input pins, you can also change whether the Alert pin goes HIGH or LOW when in alert state. Please see the [API documentation](https://github.com/naylom/OilerLib/wiki/Library-Usage).

The sensors that detect if oil has dripped can potentially give multiple readings for a single drip. To prevent erroneous readings the code ignores readings that occur within a specified tolerance. This tolerance defaults to 150 ms. This can be changed per motor senorthrough the api in SetMotorSensorDebounce call.
Please see the [API documentation](https://github.com/naylom/OilerLib/wiki/Library-Usage).
