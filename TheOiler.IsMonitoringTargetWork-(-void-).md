> **bool	IsMonitoringTargetWork ( void );**
### Example
```C++
if ( TheOiler.IsMonitoringTargetWork () == true )
{
    // The Oiler is using work done by the target machine (e.g. lathe) to determine when to restart paused pump motors
}
else
{
    // The Oiler using other wake up events to determine when to restart paused pump motors
}
```		
### Description
true if monitoring target machine completing configured units of work (e.g. number of revs of lathe spindle)
Checks if the wake up event that causes motors to be restarted is set to be when the the target machine (ie the machine being oiled) has completeda configured number of works units, for a lathe this could be spindle revolutions. Note the system starts work units of the target machine when the motor is paused.
### Parameters
None
### Returns
true if oiling starts as a result of target machine completing work, else false.
