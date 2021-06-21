> **bool	IsMotorRunning ( uint8_t uiMotorNum );**
### Example
```C++
if ( TheOiler.IsMotorRunning ( 1 ) == true )
{
    // The second added motor is running
}
else
{
    //  Either the specified motor is not running or the motor number provided was invalid
}
```	
### Description
Checks if the specified motor is running. Motors are indexed, starting at 0, in the order they are added to TheOiler so the first motor is number 0 and the second number 1 etc.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorNum | number of motor to check |
### Returns
true if the specified motor is running , else false
