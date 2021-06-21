> **bool	AddMotor ( uint8_t uiPin1, uint8_t uiPin2, uint8_t uiPin3, uint8_t uiPin4, uint32_t ulSpeed, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS );**
### Example
```C++
if ( TheOiler.AddMotor ( 3,4,5,6, 800, 11, 2) == false )
{
    // add motor failed
}
else
{
    // add motor succeeded, stepper driver connected to pins 3,4,5,6 speed set to 800, sensor connected to pin 11, pause after 2 drips
}
```
### Description
Add details of a four pin stepper driver / motor used to pump oil. Tested with ULN2003 driver.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiPin1 | digital pin number that connects to first stepper driver pin |
| uiPin2 | digital pin number that connects to second stepper driver pin |
| uiPin3 | digital pin number that connects to third stepper driver pin |
| uiPin4 | digital pin number that connects to fourth stepper driver pin |
| ulSpeed | speed signals sent to driver in 0.5 millisecond units. 800 seems to work well |
| uiWorkPin | digital pin number of sensor that signals when this motor pumps oil |
| uiWorkTarget | number of signals from sensor on uiWorkPin after which this motor should be paused, if not provided defaults to NUM_MOTOR_WORK_EVENTS |
### Returns
true if successful, otherwise false