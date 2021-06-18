There are two precreated objects that the Library user can manipulate as follows:

# TheOiler

The primary object of the Library. This exposes the following functions designed to be user by the library user:

## Operational functions

## Query functions

# TheMachine

This object is created but its use is optional. It is only needed if the machine being oiled can provide signals about its state. It exposes the following functions designed to be used by the library user:
## Operational functions
bool			AddFeatures ( uint8_t uiActivePin, uint8_t uiWorkPin, uint8_t uiActiveUnitTarget, uint8_t uiWorkUnitTarget );

bool			SetActiveTimeTarget ( uint32_t ulTargetSecs );

bool			SetWorkTarget ( uint32_t ulTargetUnits );
## Query functions
uint32_t		GetActiveTime ( void );						// Active time in secs since oiler stopped

uint32_t		GetWorkUnits ( void );						// number of work units since oiler stopped

