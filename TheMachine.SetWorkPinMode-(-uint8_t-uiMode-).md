> **bool			SetWorkPinMode ( uint8_t uiMode );**
### Example
```C++
if ( TheMachine.SetWorkPinMode ( INPUT ) == true )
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
