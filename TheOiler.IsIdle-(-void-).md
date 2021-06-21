> **bool	IsIdle ();**
### Example
```C++
if ( TheOiler.IsIdle () == true )
{
    // The Oiler is in Idle state waiting for a wake up event to restart motor(s)
}
else
{
    // The Oiler is either Off or Oiling
}
```
### Description
Checks the internal state of TheOiler. Idle implies all motors are not running but will restart when wake up event occurs
### Parameters
None
### Returns
true if internal state is Idle, else false which could mean the Oiler is Off or Oiling.
