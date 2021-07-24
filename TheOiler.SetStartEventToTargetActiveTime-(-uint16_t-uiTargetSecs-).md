> **bool	SetStartEventToTargetActiveTime ( uint16_t uiTargetSecs );**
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
| uiTargetSecs | Number of seconds to elapse |
### Returns
true if successful, false otherwise
