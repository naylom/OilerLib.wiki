> **uint32_t	GetTimeSinceMotorStarted ( uint8_t uiMotorIndex );**
### Example
```C++
uint32_t ulRunningSecs = TheOiler.GetTimeSinceMotorStarted ( 1 );     // Get time second motor has been running
```	
### Description
Get time in seconds that the specified motor has been running. Note this is the time since it was last restarted. Note that motors are indexed in the order they are added to the Oiler with the first motor being index 0 and the second being 1 etc.
### Parameters
| Parameter | Description |
|-----------|-------------| 
|uiMotorIndex |number of motor to check|
### Returns
Time in seconds since motor started
