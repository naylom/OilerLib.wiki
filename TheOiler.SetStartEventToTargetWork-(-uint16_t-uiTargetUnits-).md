> **bool	SetStartEventToTargetWork ( uint16_t uiTargetUnits );**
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
| uiTargetUnits | Number of work units to occur |
### Returns
true if successful, false otherwise
