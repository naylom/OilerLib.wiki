> **uint32_t		GetWorkUnits ( void );**
### Example
```C++
uint32_t ulWorkUnits = TheMachine.GetWorkUnits  ();     // Get units of work done by the machine
```
### Description
Returns the number of work units (eg revolutions of lathe spindle) since the motors stopped running.
### Parameters
None
### Returns
Number of work units since oiler stopped