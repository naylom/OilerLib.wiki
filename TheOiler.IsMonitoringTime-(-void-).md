> **bool	IsMonitoringTime ( void );**
### Example
```C++
if ( TheOiler.IsMonitoringTime () == true )
{
    // The Oiler is using elapsed time to determine when to restart paused pump motors
}
else
{
    // The Oiler using other wake up events to determine when to restart paused pump motors
}
```		
### Description
This is the basic mode of the Oiler and does not require inputs from the machine being oiled. After a motor has completed oiling and is paused, in this mode the Oiler waits a configured number of seconds and restarts the motor.
### Parameters
None
### Returns
true if oiling starts as a result of configured number of seconds elapsing, else false.
