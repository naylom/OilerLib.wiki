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
