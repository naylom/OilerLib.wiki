There are two precreated objects that the Library user can manipulate as follows:

# TheOiler

The primary object of the Library. This exposes the following functions designed to be called by the library user:

## Operational functions
***
>[bool On()](https://github.com/naylom/OilerLib/wiki/TheOiler.On())
***
> [void Off()](https://github.com/naylom/OilerLib/wiki/TheOiler.Off())
***
> [void AddMachine ( TargetMachine* pMachine)](https://github.com/naylom/OilerLib/wiki/TheOiler.AddMachine-(-TargetMachineClass*-pMachine-))
***
> [bool	AddMotor ( uint8_t uiPin1, uint8_t uiPin2, uint8_t uiPin3, uint8_t uiPin4, uint32_t ulSpeed, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS )](https://github.com/naylom/OilerLib/wiki/TheOiler.AddMotor-(-uint8_t-uiPin1,-uint8_t-uiPin2,-uint8_t-uiPin3,-uint8_t-uiPin4,-uint32_t-ulSpeed,-uint8_t-uiWorkPin,-uint8_t-uiWorkTarget-=-NUM_MOTOR_WORK_EVENTS-))
***
> [bool	AddMotor ( uint8_t uiPin, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS )](https://github.com/naylom/OilerLib/wiki/TheOiler.AddMotor-(-uint8_t-uiPin,-uint8_t-uiWorkPin,-uint8_t-uiWorkTarget-=-NUM_MOTOR_WORK_EVENTS-))
***
> [void SetAlert ( uint8_t uiAlertPin, uint32_t uiAlertThreshold )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetAlert-(-uint8_t-uiAlertPin,-uint32_t-uiAlertThreshold-))
***
> [bool	SetAlertLevel ( uint8_t uiLevel )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetAlertLevel-(-uint8_t-uiLevel-))
***
> [void	SetMotorsBackward ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetMotorsBackward-(-void-))
***
> [void	SetMotorsBackward ( uint8_t uiMotorIndex )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetMotorsBackward-(-uint8_t-uiMotorIndex-))
***
> [void	SetMotorsForward ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetMotorsForward-(-void-))
***
> [void	SetMotorsForward ( uint8_t uiMotorIndex )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetMotorsForward-(-uint8_t-uiMotorIndex-))
***
> [bool SetMotorSensorDebounce ( uint8_t uiMotorIndex, uint16_t uiDelayms )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetMotorSensorDebounce-(-uint8_t-uiMotorIndex,-uint16_t-uiDelayms-))
***
> [bool	SetMotorWorkPinMode( uint8_t uiMotorIndex, uint8_t uiMode)](https://github.com/naylom/OilerLib/wiki/TheOiler.SetMotorWorkPinMode(-uint8_t-uiMotorIndex,-uint8_t-uiMode))
***
> [bool	SetStartEventToTargetActiveTime ( uint16_t uiTargetSecs )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetStartEventToTargetActiveTime-(-uint16_t-uiTargetSecs-))
***
> [bool	SetStartEventToTargetWork ( uint16_t uiTargetUnits )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetStartEventToTargetWork-(-uint16_t-uiTargetUnits-))
***
> [bool	SetStartEventToTime ( uint16_t uiElapsedSecs )](https://github.com/naylom/OilerLib/wiki/TheOiler.SetStartEventToTime-(-uint16_t-uiElapsedSecs-))
## Query functions
> [bool	AllMotorsStopped ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.AllMotorsStopped-(-void-))
***
> [bool	IsIdle ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsIdle-(-void-))
***
> [bool	IsOff ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsOff-(-void-))
***
> [bool	IsOiling ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsOiling-(-void-))
***
> [bool	IsMonitoringTargetPower ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsMonitoringTargetPower-(-void-))
***
> [bool	IsMonitoringTargetWork ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsMonitoringTargetWork-(-void-))
***
> [bool	IsMonitoringTime ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsMonitoringTime-(-void-))
***
> [bool	IsMotorRunning ( uint8_t uiMotorNum )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsMotorRunning-(-uint8_t-uiMotorNum-))
***
> [bool IsAlert ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.IsAlert())
***
> [uint16_t	GetMotorWorkCount ( uint8_t uiMotorNum )](https://github.com/naylom/OilerLib/wiki/TheOiler.GetMotorWorkCount-(-uint8_t-uiMotorNum-))
***
> [uint32_t	GetTimeOilerIdle ( void )](https://github.com/naylom/OilerLib/wiki/TheOiler.GetTimeOilerIdle-(-void-))
***
> [uint32_t	GetTimeSinceMotorStarted ( uint8_t uiMotorIndex )](https://github.com/naylom/OilerLib/wiki/TheOiler.GetTimeSinceMotorStarted-(-uint8_t-uiMotorIndex-))
# TheMachine

This object is created but its use is optional. It is only needed if the machine being oiled can provide signals about its state. It exposes the following functions designed to be used by the library user:
## Operational functions
> [bool			AddFeatures ( uint8_t uiActivePin, uint8_t uiWorkPin, uint8_t uiActiveUnitTarget, uint8_t uiWorkUnitTarget )](https://github.com/naylom/OilerLib/wiki/TheMachine.AddFeatures-(-uint8_t-uiActivePin,-uint8_t-uiWorkPin,-uint8_t-uiActiveUnitTarget,-uint8_t-uiWorkUnitTarget-))
***
> [bool			SetActiveTimeTarget ( uint32_t ulTargetSecs )](https://github.com/naylom/OilerLib/wiki/TheMachine.SetActiveTimeTarget-(-uint32_t-ulTargetSecs-))
***
> [bool			SetWorkTarget ( uint32_t ulTargetUnits )](https://github.com/naylom/OilerLib/wiki/TheMachine.SetWorkTarget-(-uint32_t-ulTargetUnits-))
***
> [bool			SetActivePinMode ( uint8_t uiMode )](https://github.com/naylom/OilerLib/wiki/TheMachine.SetActivePinMode-(-uint8_t-uiMode-))
***
> [bool			SetActiveState ( uint8_t uiMode )](https://github.com/naylom/OilerLib/wiki/TheMachine.SetActiveState-(-uint8_t-uiState-))
***
> [bool			SetWorkPinMode ( uint8_t uiMode )](https://github.com/naylom/OilerLib/wiki/TheMachine.SetWorkPinMode-(-uint8_t-uiMode-))
## Query functions
> [uint32_t		GetActiveTime ( void )](https://github.com/naylom/OilerLib/wiki/TheMachine.GetActiveTime-(-void-))
***
> [uint32_t		GetWorkUnits ( void )](https://github.com/naylom/OilerLib/wiki/TheMachine.GetWorkUnits-(-void-))
