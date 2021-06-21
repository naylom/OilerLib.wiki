> **uint32_t	GetTimeOilerIdle ( void );**
### Example
```C++
uint32_t ulIdleSecs = TheOiler.GetTimeOilerIdle ();     // Get time Oiler has not been oiling
```	
### Description
Get the time, in seconds, that the Oiler has been in Idle mode, i.e. all motors not running
### Parameters
None
### Returns
Time in seconds the Oiler has been idle 
