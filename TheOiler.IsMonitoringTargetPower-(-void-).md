> **bool	IsMonitoringTargetPower ( void );**
### Example
```C++
if ( TheOiler.IsMonitoringTargetPower () == true )
{
    // The Oiler is using elapsed seconds of the target machine (e.g. lathe) having power to determine when to restart paused pump motors
}
else
{
    // The Oiler using other wake up events to determine when to restart paused pump motors
}
```
### Description
Checks if the wake up event that causes motors to be restarted is set to be when the the target machine (ie the machine being oiled) has had power for a configured number of seconds. Note the system starts counting seconds of target machine power when the motor is paused. If the target machine is powered off, counting stops and is restarted when power is turned back on.
### Parameters
None
### Returns
true if oiling starts as a result of target machine having power for configured seconds, else false.
