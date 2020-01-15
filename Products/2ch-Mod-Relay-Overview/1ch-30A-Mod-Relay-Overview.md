# 1 CHANNEL 5V 30A RELAY MODULE
![](images/1ch-30A-Mod-Relay-Overview_1.jpg)
## Description
The relay module is a 1-channel logically operated switch that allows you to turn on or off a circuit that operates at voltage and/or current much higher than a microcontroller could handle, 110-220V AC / 30A for this particulate module.
This relay is galvanically isolated, i.e., there is no electrical connection between the low voltage circuit operated by the microcontroller logic and the high power circuit. The relay protects MCU from AC cirquit.
This module has three connections named NC, COM, and NO. Depending on the input signal trigger mode, the jumper cap can be placed at high level effective mode which ‘closes’ the normally open (NO) switch at high level input and at low level effective mode which operates the same but at low level input.

## Specifications
* On-board EL817 photoelectric coupler with strong photoelectric anti-interference isolating ability 
* On-board 5V, 10A / 250VAC, 30A / 30VDC relays
* Endurance: 100000 cycles
* Module has diode current protection, short response time
* PCB Size: 71mm x 31mm
## Pin Configuration
![](images/1ch-30A-Mod-Relay-Overview_2.jpg)
1. SGND: ground
2. IN: high/low output
4. GND: ground
5. VCC: 5V DC

## Wiring Diagram
![](images/1ch-30A-Mod-Relay-Overview_3.jpg)
![](images/1ch-30A-Mod-Relay-Overview_3.png)

## Schematic Diagram
![](images/1ch-30A-Mod-Relay-Overview_4.png)

## Sample Sketch

~~~cpp
void setup(){
 pinMode(5, OUTPUT);
}
void loop(){
 digitalWrite(5, LOW);
 delay(2000);
 digitalWrite(5, HIGH);
 delay(2000);
}
~~~

## How to Test

The components to be used are:
* Microcontroller (any [RobotDyn MCU](https://robotdyn.com/catalog.html) or arduino-compatible controller)
* 1 channel 5V 30A relay module
* Pin connectors
* Breadboard
* USB cable

1. Connect the components based on the figure shown in the wiring diagram using
pin connectors. VCC and COM pin is connected to the 5V power supply, GND
pin is connected to the GND, IN1 and IN2 pins are connected to the digital I/O
pin. Pin number will be based on the actual program code.
2. After hardware connection, insert the sample sketch into the Arduino IDE.
3. Using a USB cable, connect the ports from the microcontroller to the computer.
4. Upload the program.
5. Connect an AC-powered lamp to the AC power *ground* and to *phase line* via the relay using the NC connector
***Be very careful working with AC circuits as high AC power can injure or kill***
6. Power up the MCU and observe the lamp switching on and off for 2 seconds repeatedly


