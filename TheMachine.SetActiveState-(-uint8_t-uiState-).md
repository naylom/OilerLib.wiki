> **bool			SetActiveState ( uint8_t uiState );**
### Example
```C++
if ( TheMachine.SetActiveState ( INPUT ) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
This sets wether a HIGH or LOW signal on the input pin that is used to receive a signal from the target machine when it has power indicates power is on. Valid options for uiState are HIGH or LOW. If this function is not called the default is HIGH. This is best called before TheMachine is used in a TheOiler.AddMachine() call.
### Parameters
| Parameter | Description |
|-----------|-------------| 
|uiState|Signal level indicating power is on|
### Returns
true if successful, else false
