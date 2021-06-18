There are two precreated objects that the Library user can manipulate as follows:

# TheOiler

The primary object of the Library. This exposes the following functions designed to be user by the library user:

## Operational functions
***

>**bool	On ();**
### syntax
```C++
TheOiler.On();
```
### Description
This will start all added motors<br>
### Parameters
None
### Returns
Nothing
***

void	Off ();		// Stop all motors
### Description
### Parameters
### Returns
***

void	AddMachine ( TargetMachineClass* pMachine );	// optionally called to inform oiler we have a target machine that can be queried
### Description
### Parameters
### Returns
***

bool	AddMotor ( uint8_t uiPin1, uint8_t uiPin2, uint8_t uiPin3, uint8_t uiPin4, uint32_t ulSpeed, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS );		// FourPin Stepper version
### Description
### Parameters
### Returns
***

bool	AddMotor ( uint8_t uiPin, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS );		// 1 pin relay version
### Description
### Parameters
### Returns
***

bool	SetAlert ( uint8_t uiAlertPin, uint32_t uiAlertMultiple );	// Set the pin to be signalled when oiling is delayed.
### Description
### Parameters
### Returns
***

void	SetMotorsBackward ( void );					// Set direction of all motors

***

void	SetMotorsBackward ( uint8_t uiMotorIndex );			// set direction of specified motor

***

void	SetMotorsForward ( void );					// Set direction of all motors

***

void	SetMotorsForward ( uint8_t uiMotorIndex );			// Set direction of specified motor

***

bool	SetStartEventToTargetActiveTime ( uint32_t ulTargetSecs );	// set time target machine (eg lathe) has power to be event that causes motors to restart oiling

***

bool	SetStartEventToTargetWork ( uint32_t ulTargetUnits );		// set amount of work done by target machine ( eg lathe) to be event that causes motors to restart oiling

***

bool	SetStartEventToTime ( uint32_t ulElapsedSecs );			// set elapsed time to be event that causes motors to restart oiling
## Query functions
bool	AllMotorsStopped ( void );					// true if no motors active

***

bool	IsIdle ();							// true if all motors are paused waiting for event to start again

***

bool	IsOff ( void );							// true if system is off

***

bool	IsOiling ( void );						// true if at least one motor is running (ie pumping oil)

***

bool	IsMonitoringTargetPower ( void );				// true if oiling starts as a result of target machine having power for configured seconds

***

bool	IsMonitoringTargetWork ( void );				// true if monitoring target machine completing configured units of work (e.g. number of revs of lathe spindle)

***

bool	IsMonitoringTime ( void );					// true if oiling starts as a result of configured number of seconds elapsing

***

bool	IsMotorRunning ( uint8_t uiMotorNum );				// true if specified motor is running

***

uint16_t	GetMotorWorkCount ( uint8_t uiMotorNum );		// get number of work units (oil drips) seen from specified motor since last told to start

***

uint32_t	GetTimeOilerIdle ( void );				// returns time in seconds the Oiler has been idle (all motors off)

***

uint32_t	GetTimeSinceMotorStarted ( uint8_t uiMotorIndex );	// returns time in seconds since motor started
# TheMachine

This object is created but its use is optional. It is only needed if the machine being oiled can provide signals about its state. It exposes the following functions designed to be used by the library user:
## Operational functions
bool			AddFeatures ( uint8_t uiActivePin, uint8_t uiWorkPin, uint8_t uiActiveUnitTarget, uint8_t uiWorkUnitTarget );

***

bool			SetActiveTimeTarget ( uint32_t ulTargetSecs );

***

bool			SetWorkTarget ( uint32_t ulTargetUnits );

## Query functions
uint32_t		GetActiveTime ( void );						// Active time in secs since oiler stopped

***

uint32_t		GetWorkUnits ( void );						// number of work units since oiler stopped

