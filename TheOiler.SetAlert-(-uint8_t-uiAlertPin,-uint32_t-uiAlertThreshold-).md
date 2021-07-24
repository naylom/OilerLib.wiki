> **void	SetAlert ( uint8_t uiAlertPin, uint32_t uiAlertThreshold );**
### Example
```C++
TheOiler.SetAlert  ( 9, 60 );
```
### Description
Sets the pin to be signalled when oiling is delayed, use NOT_A_PIN if software monitoring is only required. 
If a motor has still not met its target number of drips after uiAlertThreshold pump restart criteria then an Alert state is entered and can be checked with TheOiler.IsAlert(). If a pin is assigned then a signal is raised on the specified pin.
### Parameters
| Parameter | Description |
|-----------|-------------| 
| uiAlertPin | digital pin number of pin that Oiler will set HIGH or LOW when alert state occurs, use NOT_A_PIN if not needed |
|uiAlertThershold | Sets the threshold for an alert. If more seconds / units of work as used to restarts pumps occurs generate alert. Should be larger than the threshold configured to trigger restarting the pumps |
### Returns
nothing