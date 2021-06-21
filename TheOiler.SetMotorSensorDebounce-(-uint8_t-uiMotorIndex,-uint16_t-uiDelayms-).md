> **bool	SetMotorSensorDebounce ( uint8_t uiMotorIndex, uint16_t uiDelayms );**
### Example
```C++
// Set the debounce threshold to 100 ms for the sensor associated with the second motor
if ( TheOiler.SetMotorSensorDebounce ( 1, 100 ) == false )
{
    // Set debounce failed
}
else
{
    // Set debounce succeeded
}
```
### Description
Set the time in milliseconds that must occur between two signals from the motor output sensor of the specified motor in order for the signal to be counted. Note that motors are ordered in the sequence they are added, so motor index 0 is the first motor added and 1 is the second motor added etc. If the value is not changed by using this function it defaults to 150ms.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorIndex| number of the motor to which the sensor is associated |
| uiDelayms  |  millisecond delay required |
### Returns
true if successful, otherwise false