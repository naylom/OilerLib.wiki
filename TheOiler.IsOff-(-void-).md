> **bool	IsOff ( void );**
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
