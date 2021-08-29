> **bool			AddFeatures ( uint8_t uiActivePin, uint8_t uiWorkPin );**
### Example
```C++
// Configure TheMachine to get lathe power signal on Pin 2, revolution complete signal on Pin 3
if ( TheMachine.AddFeatures ( 2, 3 ) == true )
{
    // The configuration was accepted.
}
else
{
    // The configuration failed.
}
```	
### Description
The call is used to configure TheMachine with which pins provide machine (e.g. lathe) input and what threshholds are used to restart motors when using these inputs to wake up the Oiler. The two inputs are machine has power and machine has done a unit of work (e.g. a spindle revolution). If the machine being oiled only supports one of these two inputs the other one should have its pin number set to NOT_A_PIN.<br>
This function should called successfully before calling TheOiler.AddMachine().
### Parameters
| Parameter | Description |
|-----------|-------------| 
|uiActivePin| digital pin that is HIGH when machine is powered on|
|uiWorkPin| digital pin that pulses HIGH when work unit is done|

### Returns
true if configuration accepted, else false
