> **bool	IsAlert (  void );**
### Example
```C++
if ( TheOiler.IsAlert  () == true )
{
   // raise alert to user interface
}
```
### Description
Checks if TheOiler is in an Alert state ie one mor motors has not completed oiling in multiple * event that restarts pumps.
### Parameters
| Parameter | Description |
|-----------|-------------| 
None

### Returns
true if in Alert state, otherwise false