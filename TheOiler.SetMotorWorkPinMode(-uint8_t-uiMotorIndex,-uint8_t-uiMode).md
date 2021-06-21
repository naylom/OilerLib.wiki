> **bool	SetMotorWorkPinMode( uint8_t uiMotorIndex, uint8_t uiMode);**	
### Example
```C++
// set the pin attached to the sensor used with motor 2 to INPUT_PULLUP
if ( TheOiler.SetMotorWorkPinMode( 2, INPUT_PULLUP ) == false )
{
    // SetMotorWorkPinMode failed
}
else
{
    // SetMotorWorkPinMode succeeded
}
```
### Description
This allows the user to set the mode of the pin associated with the specified motor to be set to INPUT or INPUT_PULLUP. The default is INPUT_PULLUP. If the user needs to change this then this call should be made prior to starting the Oiler (ie before calling TheOiler.On()).
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorIndex| Number of motor, motors are numbered in order added, so 0 is first, 1 is second etc |
|uiMode| valid values are INPUT or INPUT_PULLUP|
### Returns
true if successful, false otherwise
