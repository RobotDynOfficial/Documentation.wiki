A [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) lets you control the amount of electrical power supplied to an 110/220V AC circuit in a very efficient way. Dimmers are used e.g., to tune brightness of electric lighting or control speed of an AC electric motor, etc. 
Whereas in a low-voltage circuit you could use a potentiometer for a similar purpose, in a high-power circuit it is ineffective, as potentiometer dissipate the spare electrical power in a for of heat, while a dimmer takes as much electrical power from a source as needed. This is achieved by using a powerful logically-controlled semicondactor component, Triac, that opens, i.e., becomes conductive for specific parts of time when the source AC voltage passes certain parts of it's periodical change, for example, from 0 to 1/2 of it's maximum voltage, and breaks the circuit when the voltage passes it's higher-value phase.

Lately, dimmers have become a popular component of smart home systems. For example, when you need to smoothly change the light brightness. The lamp is slowly turning ON or OFF, creating a comfortable atmosphere. Dimmer works most effective with incandescent and ***dimmable*** LED lamps. It gets less stable with low brightness dimmable LED lamps, but with moderate and high brightness it will perform a solid job. Note that luminescent lamps (gas discharge lamps) do not support dimming.

High-voltage part of a [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) is ***galvanically isolated*** from the control (logic) part, to exclude any possibility of high voltage propagation to a microcontroller or, even worse, to user controls.

The logical level is tolerant to 5V and 3.3V, therefore it can be connected to any microcontroller with 5V or 3.3V level logic.

 With Arduino IDEyou can control a RobotDyn AC Dimmer module with our specially developed and maintained RBDdimmer.h library, which uses external interrupts and process time interrupts. It greatly simplifies the development of your code and helps you focus on essentials. Obviously, you can control multiple [RobotDyn Dimmer Modules](https://robotdyn.com/catalogsearch/result/?q=dimmer) with just one microcontroller.

[Download RBDDimmer.h](https://github.com/RobotDynOfficial/RBDDimmer/archive/master.zip) library and a few browse the examples provided in the `**Documents**` folder from our [GitHub repository](https://github.com/RobotDynOfficial/RBDDimmer) or [clone it](https://github.com/RobotDynOfficial/RBDDimmer.git). We are constantly updating our library, so we recommend to check or subscribe for the repository  updates or subscribe to our newsletter.

A [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) communicates with a microcontroller via two digital pins. First (Zero) informs the microcontroller of AC voltage passing zero 100 (for a 50Hz power source) or 120 (for a 60Hz power source) times every second, generating an interrupt in the microcontroller. Second (DIM/PSM) to allows the microcontroller to turn the power supplied to a connected AC circuit ON and OFF.

Note that Zero must be connected to a designated microcontroller pin (which could be different for various microcontrollers like Uno, Nano, Leonardo, Mega, etc.), since it it must be a pin that can generate an interrupt in the microcontroller.

```
***ATTENTION:***
We not recommend to use a [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) with normal LEDs (Notice: dimmable LED lamps ***can** indeed be used with a [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer)), luminescent lamps or any other lamps with built-in brightness regulator!
```