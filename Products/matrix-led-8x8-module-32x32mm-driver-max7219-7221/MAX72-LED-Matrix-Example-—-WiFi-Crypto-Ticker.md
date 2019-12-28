# LED Matrix WiFi Crypto Ticker

In this example we build a fancy gadget: standalone WiFi device that can display live exchange rates of various cryptocurrencies on a gorgeous **[Robotdyn LED Matrix](https://robotdyn.com/matrix-led-8x8-module-32x32mm-driver-max7219-7221-red.html)** display that resembles stock exchange tickers.

## MCU

<img align="right" width=250 src="https://raw.githubusercontent.com/wiki/RobotDynOfficial/Documentation/images/MAX72-LED-Matrix-Example-%E2%80%94-WiFi-Crypto-Ticker_1.jpg">

We will use **[RobotDyn WiFi D1 MINI](https://robotdyn.com/wifi-d1-mini-esp8266-dev-board-usb-ch340g.html)** microcontroller. This tiny board is a full-featured microcontroller with WiFi capability. It can be programmed in Arduino IDE with C++ or MicroPython. In this example we will use Arduino IDE and C++.
<br/>
<br/>
<br/>

## MAX7219/7221 LED Matrix

<img align="right" width=250 src="https://raw.githubusercontent.com/wiki/RobotDynOfficial/Documentation/images/MAX72-LED-Matrix-Example-%E2%80%94-WiFi-Crypto-Ticker_2.jpg">
MAX7219/7221 LED matrix driver chip allows to control a LED matrix module with only 5 SPI pins, whereas raw LED matrix would require 8(rows)+8(columns)+1(GND)=17 pins! But not only that, you can daisy-chain LED matrix modules and still need only 5 pins to control them!
<br/>
<br/>
<br/>

## Wiring

You only need to connect the MCU to the first of the matrices and solder the matrix modules to each other, SDO to SDI, SCL->SCL, CS->CS, GND->GND, 5V->5V.

|MCU|LED Matrix
|---|---|
|5V|5V|
|GND|GND|
|D7|SDI|
|D8|CS|
|D5|SCL|

![](images/MAX72-LED-Matrix-Example-%E2%80%94-WiFi-Crypto-Ticker_3.png)

## Network set-up

In this sketch we will use a hard-coded WiFi SSID and password. Change "SSID" and "PASSWORD" values to correct SSID and password of your WiFi network.

## Exchange Data Access

The microcontroller will access APIs of 2 crypto exchanges: Coinbase at https://api.pro.coinbase.com and Binance at https://api.binance.com and retieve trade data in JSON format. The authenticity of connections is being checked by hard-coded SHA-1 fingerprints of these HTTPS sites. This is necessary to make sure that your ticker is not tricked by a malicious hacker to displaying wrong exchange rates leading you to bad financial decisions!
If your device fails to connect to any of these services please check the actual SHA-1 fingerprint of the service by opening it's URL in your browser going to the service URL (e.g., api.binance.com) and checking the fingerprint by clicking on the lock symbol in the address bar. If it doesn't match with the value in the sketch, please correct it. Fingerprints are correct as of the time of publication.

## Tuning the Sketch to Your Preferences

You can choose what coins you want to display in configureCoins() function and setting the correct number of coins being monitored in TOTAL_COINS #define.

Set the correct number of LED matrix modules in the chain in `#define MAX_DEVICES`
