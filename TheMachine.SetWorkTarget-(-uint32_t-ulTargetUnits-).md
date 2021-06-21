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
