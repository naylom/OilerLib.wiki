### Example
```C++
if ( TheOiler.AddMotor ( 7, 12 ) == false )
{
    // add motor failed
}
else
{
    // add motor succeeded, relay on pin 7, sensor on pin 12, defaulted  pausing after 3 drips
}
```
### Description
Add details of a 1 pins relay used to drive a dc motor that pumps oil.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiPin | digital pin number that connect to the relay |
| uiWorkPin | digital pin number of sensor that signals when this motor pumps oil |
| uiWorkTarget | number of signals from sensor on uiWorkPin after which this motor should be paused, if not provided defaults to NUM_MOTOR_WORK_EVENTS |
### Returns
true if successful, otherwise false