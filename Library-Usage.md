There are two precreated objects that the Library user can manipulate as follows:

# TheOiler

The primary object of the Library. This exposes the following functions designed to be called by the library user:

## Operational functions
***

>**bool	On ();**
### Example
```C++
if ( TheOiler.On() == true )
{
}
```
### Description
This will start all added motors<br>
### Parameters
None
### Returns
true if successful, false otherwise
***

> **void	Off ();**
### Example
```C++
if ( TheOiler.Off() == true )
{
}
```
### Description
This will stop all added motors<br>
### Parameters
None
### Returns
true if successful, otherwise false
***

> **void	AddMachine ( TargetMachineClass\* pMachine );**
### Example
```C++
TheOiler.AddMachine ( &TheMachine );
```
### Description
Optionally called to inform oiler of the target machine that can be queried
### Parameters
| Parameter | Description |
|-----------|-------------| 
|pMachine | must be &TheMachine as per example above |
### Returns
Nothing
***

> **bool	AddMotor ( uint8_t uiPin1, uint8_t uiPin2, uint8_t uiPin3, uint8_t uiPin4, uint32_t ulSpeed, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS );**
### Example
```C++
if ( TheOiler.AddMotor ( 3,4,5,6, 800, 11, 2) == false )
{
    // add motor failed
}
else
{
    // add motor succeeded, stepper driver connected to pins 3,4,5,6 speed set to 800, sensor connected to pin 11, pause after 2 drips
}
```
### Description
Add details of a four pins stepper driver / motor used to pump oil. Tested with ULN2003 driver.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiPin1 | digital pin number that connects to first stepper driver pin |
| uiPin2 | digital pin number that connects to second stepper driver pin |
| uiPin3 | digital pin number that connects to third stepper driver pin |
| uiPin4 | digital pin number that connects to fourth stepper driver pin |
| ulSpeed | speed signals sent to driver in 0.5 millisecond units. 800 seems to work well |
| uiWorkPin | digital pin number of sensor that signals when this motor pumps oil |
| uiWorkTarget | number of signals from sensor on uiWorkPin after which this motor should be paused, if not provided defaults to NUM_MOTOR_WORK_EVENTS |
### Returns
true if successful, otherwise false
***
> **bool	AddMotor ( uint8_t uiPin, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS );**
### Example
```C++
if ( TheOiler.AddMotor ( 7, 12 ) == false )
{
    // add motor failed
}
else
{
    // add motor succeeded, relay on pin 7, sensor on pin 12, defaulted  pausing after 3 drips
}
```
### Description
Add details of a 1 pins relay used to drive a dc motor that pumps oil.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiPin | digital pin number that connect to the relay |
| uiWorkPin | digital pin number of sensor that signals when this motor pumps oil |
| uiWorkTarget | number of signals from sensor on uiWorkPin after which this motor should be paused, if not provided defaults to NUM_MOTOR_WORK_EVENTS |
### Returns
true if successful, otherwise false
***

> **bool	SetAlert ( uint8_t uiAlertPin, uint32_t uiAlertMultiple );**
### Example
```C++
if ( TheOiler.SetAlert  ( 9, 3 ) == false )
{
    // Set Alert failed
}
else
{
    // Set Alert succeeded, output signal on pin 9, use a multiple of 3
}
```
### Description
Set the pin to be signalled when oiling is delayed. If a motor has still not met its target number of drips after uiAlertMultiple * restart pump criteria then a signal is raised on the specified pin.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiAlertPin | digital pin number of pin that Oiler will pull HIGH when alert state occurs |
|uiAlertMultiple  | Sets the threshold for an alert. If more than multiple * event that restarts pumps occurs generate alert |
### Returns
true if successful, otherwise false
***

> **bool	SetAlertLevel ( uint8_t uiLevel );**
### Example
```C++
if ( TheOiler.SetAlertLevel  ( LOW ) == false )
{
    // SetAlertLevel failed
}
else
{
    // Set Alert succeeded, will now signal LOW when in error state
}
```
### Description
Sets the level of the pin used to alert when oiling is delayed. If this is not called the default is HIGH.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiLevel | HIGH or LOW |
### Returns
true if successful, otherwise false
***

> **void	SetMotorsBackward ( void );**
### Example
```C++
TheOiler.SetMotorsBackward ();                   // Set all motors added moving backwards
```
### Description
Set direction of all motors. Does nothing on a relay based motor which is simply on or off
### Parameters
None
### Returns
Nothing
***
> **void	SetMotorsBackward ( uint8_t uiMotorIndex );**
### Example
```C++
TheOiler.SetMotorsBackward ( 2 );                   // Set third motor added moving backwards
```
### Description
Set direction of the specified motor. Note motors are numbered in the order they were added using the AddMotor function. The first motor starts at index 0.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorIndex | zero based index of motor to change |
### Returns
Nothing
***

> **void	SetMotorsForward ( void );**
### Example
```C++
TheOiler.SetMotorsForward ();          // Set all motors added moving forwards
```
### Description
Set direction of all motors. Does nothing on a relay based motor which is simply on or off
### Parameters
None
### Returns
Nothing
***

> **void	SetMotorsForward ( uint8_t uiMotorIndex );**
### Example
```C++
TheOiler.SetMotorsForward ( 2 );                   // Set third motor added moving forwards
```
### Description
Set direction of the specified motor. Note motors are numbered in the order they were added using the AddMotor function. The first motor starts at index 0.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorIndex | zero based index of motor to change |
### Returns
Nothing
***

> **bool	SetMotorWorkPinMode( uint8_t uiMotorIndex, uint8_t uiMode);**	
### Example
```C++
// set the pin attached to the sensor used with motor 2 to INPUT_PULLUP
if ( TheOiler.SetMotorWorkPinMode( 2, INPUT_PULLUP ) == false )
{
    // SetMotorWorkPinMode failed
}
else
{
    // SetMotorWorkPinMode succeeded
}
```
### Description
This allows the user to set the mode of the pin associated with the specified motor to be set to INPUT or INPUT_PULLUP. The default is INPUT_PULLUP. If the user needs to change this then this call should be made prior to starting the Oiler (ie before calling TheOiler.On()).
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiMotorIndex| Number of motor, motors are numbered in order added, so 0 is first, 1 is second etc |
|uiMode| valid values are INPUT or INPUT_PULLUP|
### Returns
true if successful, false otherwise
***

> **bool	SetStartEventToTargetActiveTime ( uint32_t ulTargetSecs );**
### Example
```C++
if ( TheOiler.SetStartEventToTargetActiveTime ( 60 ) == false )
{
    // SetStartEventToTargetActiveTime  failed
}
else
{
    // SetStartEventToTargetActiveTime succeeded, will restart paused motors after machine being oiled has had power for 60 elapsed seconds
}
```
### Description
This requires that AddMachine has been executed before this call and that TheMachine has been configured with a pin that signals when the machine being oiled is powered on. The parameter specifies the number of seconds of powered on time that must elapsed after which a paused pump is restarted.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| ulTargetSecs | Number of seconds to elapse |
### Returns
true if successful, false otherwise
***

> **bool	SetStartEventToTargetWork ( uint32_t ulTargetUnits );**
### Example
```C++
if ( TheOiler.SetStartEventToTargetWork ( 100 ) == false )
{
    // SetStartEventToTargetWork failed
}
else
{
    // SetStartEventToTargetWork succeeded, will restart paused motors after machine being oiled has completed a further 100 units of work
}
```
### Description
This requires that AddMachine has been executed before this call and that TheMachine has been configured with a pin that signals when the machine has completed a unit of work (e.g. a revolution of a spindle on a lathe). The parameter specifies the number of work units that must occur after which a paused pump is restarted.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| ulTargetUnits | Number of work units to occur |
### Returns
true if successful, false otherwise
***

> **bool	SetStartEventToTime ( uint32_t ulElapsedSecs );**
### Parameters
| Parameter | Description |
|-----------|-------------| 
| ulTargetSecs | Number of seconds to elapse |
### Returns
true if successful, false otherwise
## Query functions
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
***
> **bool	IsIdle ();**
### Example
```C++
if ( TheOiler.IsIdle () == true )
{
    // The Oiler is in Idle state waiting for a wake up event to restart motor(s)
}
else
{
    // The Oiler is either Off or Oiling
}
```
### Description
Checks the internal state of TheOiler. Idle implies all motors are not running but will restart when wake up event occurs
### Parameters
None
### Returns
true if internal state is Idle, else false which could mean the Oiler is Off or Oiling.
***

> **bool	IsOff ( void );**
### Example
```C++
if ( TheOiler.IsOff () == true )
{
    // The Oiler is in Off state
}
else
{
    // The Oiler is either Idle or Oiling
}
```
### Description
Checks the internal state of TheOiler. Off implies all motors are not running and will not restart until On() call is made.
### Parameters
None
### Returns
true if the Oiler is in Off state, else false which implies it is either Idle or Oiling
***

> **bool	IsOiling ( void );**
### Example
```C++
if ( TheOiler.IsOiling () == true )
{
    // The Oiler is in Oiling state waiting with at least one motor moving
}
else
{
    // The Oiler is either Off or Idle which implies no pump should be moving
}
```
### Description
Checks the internal state of TheOiler. Oiling implies at least one motor is running.
### Parameters
None
### Returns
true if the Oiler is in Oiling state, else false which implies it is either Idle or Off
***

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
***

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
***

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
***

> **bool	IsMotorRunning ( uint8_t uiMotorNum );**
### Example
```C++
if ( TheOiler.IsMotorRunning () == true )
{
    // The specified motor is running
}
else
{
    //  Either the specified motor is running or the motor number provided was invalid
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
***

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
***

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
***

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
# TheMachine

This object is created but its use is optional. It is only needed if the machine being oiled can provide signals about its state. It exposes the following functions designed to be used by the library user:
## Operational functions
> **bool			AddFeatures ( uint8_t uiActivePin, uint8_t uiWorkPin, uint8_t uiActiveUnitTarget, uint8_t uiWorkUnitTarget );**
### Example
```C++
// Configure TheMachine to get lathe power signal on Pin 2, revolution complete signal on Pin 3, if using lathe power restart motors after 60 seconds
// if using lathe work, restart motors after 100 spindle revolutions
if ( TheMachine.AddFeatures ( 2, 3, 60, 200 ) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
The call is used to configure TheMachine with which pins provide machine (e.g. lathe) input and what threshholds are used to restart motors when using these inputs to wake up the Oiler. The two inputs are machine has power and machine has done a unit of work (e.g. a spindle revolution). If the machine being oiled only supports one of these two inputs the other one should have its pin number set to NOT_A_PIN.<br>
This function should called successfully before calling TheOiler.AddMachine().
### Parameters
| Parameter | Description |
|-----------|-------------| 
|uiActivePin| digital pin that is HIGH when machine is powered on|
|uiWorkPin| digital pin that pulses HIGH when work unit is done|
|uiActiveUnitTarget| number of seconds of power after which machine is ready to be oiled|
|uiWorkUnitTarget | number of units of work after which machine is ready to be oiled|
### Returns
true if configuration accepted, else false
***

> **bool			SetActiveTimeTarget ( uint32_t ulTargetSecs );**
### Example
```C++
// change the configuration of TheMachine to restart motors after 120 seconds of machine being powered on
if ( TheMachine.SetActiveTimeTarget  ( 120 ) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
This updates the configuration of TheMachine to a new time threshold.
### Parameters
| Parameter | Description |
|-----------|-------------| 
|ulTargetSecs | new number of seconds |
### Returns
true if successful, else false
***

> **bool			SetWorkTarget ( uint32_t ulTargetUnits );**
### Example
```C++
// change the configuration of TheMachine to restart motors after 300 revs of spindle
if ( TheMachine.SetWorkTarget ( 300 ) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
This updates the configuration of TheMachine to a new work threshold
### Parameters
| Parameter | Description |
|-----------|-------------| 
|ulTargetUnits |new number of work units|
### Returns
true if successful, else false
***

> **bool			SetActivePinMode ( uint8_t uiMode );**
### Example
```C++
if ( TheMachine.SetActivePinMode ( INPUT) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
This sets the pinMode of the input pin that is configured to receive a signal from the target machine when it has power. Valid options for uiMode are INPUT or INPUT_PULLUP. If this function is not called the default is INPUT_PULLUP. This is best called before TheMachine is used in a TheOiler.AddMachine() call.
### Parameters
| Parameter | Description |
|-----------|-------------| 
|uiMode|pinMode to be used|
### Returns
true if successful, else false
***

> **bool			SetWorkPinMode ( uint8_t uiMode );**
### Example
```C++
if ( TheMachine.SetWorkPinMode ( INPUT) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
This sets the pinMode of the input pin that is configured to receive a signal from the target machine when it completes a uint of work (in a lathe example this might be a spindle revolution). Valid options for uiMode are INPUT or INPUT_PULLUP. If this function is not called the default is INPUT_PULLUP. This is best called before TheMachine is used in a TheOiler.AddMachine() call.
### Parameters
| Parameter | Description |
|-----------|-------------| 
|uiMode|pinMode to be used|
### Returns
true if successful, else false
## Query functions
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
***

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
