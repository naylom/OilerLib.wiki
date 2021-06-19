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
### Example
```C++
if ( TheOiler.SetStartEventToTime ( 30 ) == false )
{
    // SetStartEventToTime failed
}
else
{
    // SetStartEventToTime succeeded, will restart paused motors after 30 seconds elapse
}
```
### Description
This is the simplest form of setting the criteria for restarting paused pumps. It does *NOT* rely on TheMachine and no prior call to AddMachine is required. The parameter specifies the number of seconds of elapsed time that must occur after which a paused pump is restarted.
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

> bool	**IsOff ( void );**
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

bool	IsOiling ( void );						// true if at least one motor is running (ie pumping oil)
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

bool	IsMonitoringTargetPower ( void );				// true if oiling starts as a result of target machine having power for configured seconds
### Description
### Parameters
### Returns
***

bool	IsMonitoringTargetWork ( void );				// true if monitoring target machine completing configured units of work (e.g. number of revs of lathe spindle)
### Description
### Parameters
### Returns
***

bool	IsMonitoringTime ( void );					// true if oiling starts as a result of configured number of seconds elapsing
### Description
### Parameters
### Returns
***

bool	IsMotorRunning ( uint8_t uiMotorNum );				// true if specified motor is running
### Description
### Parameters
### Returns
***

uint16_t	GetMotorWorkCount ( uint8_t uiMotorNum );		// get number of work units (oil drips) seen from specified motor since last told to start
### Description
### Parameters
### Returns
***

uint32_t	GetTimeOilerIdle ( void );				// returns time in seconds the Oiler has been idle (all motors off)
### Description
### Parameters
### Returns
***

uint32_t	GetTimeSinceMotorStarted ( uint8_t uiMotorIndex );	// returns time in seconds since motor started
### Description
### Parameters
### Returns
# TheMachine

This object is created but its use is optional. It is only needed if the machine being oiled can provide signals about its state. It exposes the following functions designed to be used by the library user:
## Operational functions
bool			AddFeatures ( uint8_t uiActivePin, uint8_t uiWorkPin, uint8_t uiActiveUnitTarget, uint8_t uiWorkUnitTarget );
### Description
### Parameters
### Returns
***

bool			SetActiveTimeTarget ( uint32_t ulTargetSecs );
### Description
### Parameters
### Returns
***

bool			SetWorkTarget ( uint32_t ulTargetUnits );
### Description
### Parameters
### Returns
## Query functions
uint32_t		GetActiveTime ( void );						// Active time in secs since oiler stopped
### Description
### Parameters
### Returns
***

uint32_t		GetWorkUnits ( void );						// number of work units since oiler stopped
### Description
### Parameters
### Returns
