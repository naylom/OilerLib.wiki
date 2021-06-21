> **bool	IsOiling ( void );**
### Example
```C++
if ( TheOiler.IsOiling () == true )
{
    // The Oiler is in Oiling state waiting with at least one motor moving
}
else
{
    // The Oiler is either Off or Idle which implies no pump should be moving
}
```
### Description
Checks the internal state of TheOiler. Oiling implies at least one motor is running.
### Parameters
None
### Returns
true if the Oiler is in Oiling state, else false which implies it is either Idle or Off
