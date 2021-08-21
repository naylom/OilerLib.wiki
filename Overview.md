Welcome to the OilerLib wiki!

This repository holds the code for an Arduino library and example sketches that use it. The library uses a set of c++ objects to implement an oiling system. The intent has been to make the implementation generic and applicable to many circumstances although the first target implementation will be for a metal lathe.

Concepts  
When started the Oiler will turn on the configured motors and pause each one when its expected (per motor) output is complete. Once paused the motor will remain idle until a wake up event occurs. The basic wakeup event is simply a time threshold. Optionally the system can capture information from the machine being oiled and use this to schedule other wakeup events. The machine being oiled is represented by an object referred to as TheMachine. The user can configure this object with uo to two input signals. One identifies if the machine being oiled is powered on and the other that the machine is doing work, in the first implementation of this library to oil a metal lathe, this work will be revolutions of the lathe spindle. If TheMachine is configured then the Oiler can also restart the pump motors when the machine has been powered on for a set amount of time or when it has completed a configured amount of work - in our example a number of revolutions.<br>

The library is constructed so that it will perform its work in the background and once set running the user does not need to make any regulars calls to ensure progress. This leaves the user free to make whatever use of the arduino loop for other functionality<br>.
The code implements the following objects
* Timer - a simple scheduling mecahnism that allows other objects to have code run at regular intervals. This is not visible to the library user.
* Motor - base class for two derived motors used to drive an oil pump. Not used directly by the Library user.
* FourPinStepperMotor - a class derived from Motor that adds functionality to use a four pin stepper driver and associated motor. This was tested using a ULN2003 stepper driver and 28BJY-48 stepper motor. Library users can add multiple of these to TheOiler.
* RelayMotor - a class derived from Motor that allow use of a relay to turn a DC motor on and off.Library users can add multiple of these to TheOiler.
* Oiler - the class that manages multiple motors and for each an associated input sensor that measures if the motor has produced output, which in the initial use case, is drips of oil. This class is instantiated as TheOiler and this is what the Library user manipulates.
* TargetMachine - this class represents the machine to be oiled and is optional. If used, it provides the Oiler class with the following information on the Target machine: it can report the amount of work done by the Target Machine (in the initial use case this will be revolutions of the lathe spindle), this can be used to start the oiler after so many revolutions. The other input is an indication that the lathe is powered on which also can be used by the Oiler to determine when oil should be delivered.

Microcontroller environment

This was developed for and tested on an arduino Uno. It was tested with a ULN2003 four pin stepper driver with a  28BYJ-48 stepper motor. The primary limitation is the number of pins on the Arduino Uno, if using 1 pin relays to drive dc motors it should be possible to run upto 6 such motors.

Example code

There are 4 example sketches demonstrating use of the library and its features.