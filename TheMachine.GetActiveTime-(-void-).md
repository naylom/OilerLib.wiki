> **uint32_t		GetActiveTime ( void );**
### Example
```C++
uint32_t ulActiveSecs = TheMachine.GetActiveTime ();     // Get time power has been on
```
### Description
Returns the time, in seconds, that the machine has had powered turned on since this motors stopped oiling.
### Parameters
None
### Returns
Active time in secs since oiler stopped
