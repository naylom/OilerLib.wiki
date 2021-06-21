> **bool	AllMotorsStopped ( void );**	
### Example
```C++
if ( TheOiler.AllMotorsStopped() == false )
{
    // at least one motor is running
}
else
{
    // all motors are not moving
}
```
### Description
Checks if all motors are currently not running, says nothing about whether Oiler will restart them
### Parameters
None
### Returns
true if all motors are not running, false otherwise
