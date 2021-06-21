> **bool	SetAlertLevel ( uint8_t uiLevel );**
### Example
```C++
if ( TheOiler.SetAlertLevel  ( LOW ) == false )
{
    // SetAlertLevel failed
}
else
{
    // Set Alert succeeded, will now signal LOW when in error state
}
```
### Description
Sets the level of the pin used to alert when oiling is delayed. If this is not called the default is HIGH.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiLevel | HIGH or LOW |
### Returns
true if successful, otherwise false