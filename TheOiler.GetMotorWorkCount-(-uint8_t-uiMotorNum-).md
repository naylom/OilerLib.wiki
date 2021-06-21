> **uint16_t	GetMotorWorkCount ( uint8_t uiMotorNum );**
### Example
```C++
uint16_t uiCount = TheOiler.GetMotorWorkCount ( 1 );     // Get #drips second motor has seen
```	
### Description
This returns the number of work units (ie oil drips) the specified motor has seen since the motor was restarted. Note that motors are numbered in the order they are added to the Oiler with the first motor being index 0 and the second being 1 etc.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorNum  | number of motor to check |
### Returns
The number of work units (oil drips) seen from specified motor since last told to start.
