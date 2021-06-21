> **bool	SetAlert ( uint8_t uiAlertPin, uint32_t uiAlertMultiple );**
### Example
```C++
if ( TheOiler.SetAlert  ( 9, 3 ) == false )
{
    // Set Alert failed
}
else
{
    // Set Alert succeeded, output signal on pin 9, use a multiple of 3
}
```
### Description
Set the pin to be signalled when oiling is delayed. If a motor has still not met its target number of drips after uiAlertMultiple * restart pump criteria then a signal is raised on the specified pin.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiAlertPin | digital pin number of pin that Oiler will pull HIGH when alert state occurs |
|uiAlertMultiple  | Sets the threshold for an alert. If more than multiple * event that restarts pumps occurs generate alert |
### Returns
true if successful, otherwise false