> **void	SetMotorsForward ( uint8_t uiMotorIndex );**
### Example
```C++
TheOiler.SetMotorsForward ( 2 );                   // Set third motor added moving forwards
```
### Description
Set direction of the specified motor. Note motors are numbered in the order they were added using the AddMotor function. The first motor starts at index 0.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorIndex | zero based index of motor to change |
### Returns
Nothing