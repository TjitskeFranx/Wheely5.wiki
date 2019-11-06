# Building a beacon wheelchair recognition circuit with the HC-05 bluetooth module and Arduino

![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/Bluetooth%20module/Architecture_bluetooth-05.jpg)

## What you need
* Arduino Mega
* HC-05 Bluetooth module
* Switch push button
* 10K Ohm resistor
* Breadboard



![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/Bluetooth%20module/Circuit%20building.PNG)


## The code

### Step 1: create second serial port for the hc-05 chip

`#include <SoftwareSerial.h>`

`SoftwareSerial BTserial(10, 11); // RX | TX`

### Step 2: Initializing the hc-05 chip for scanning bluetooth devices

`void setup() {`

  `  Serial.begin(38400);`

  `  Serial.println("setup(): begin");`

  `  setupBTSerial();`

`}`

Then place the `setupBTSerial()` function at the bottom of your code.


`void setupBTSerial() {`

  `BTserial.begin(38400);` //Create the second serial port of the hc-05 chip at pin 10 RX en pin 11 TX

  `BTserial.println("AT");`  //First AT command should always be "AT" in order to enter AT-mode

  `Serial.println("10%--");`

  `delay(100);`

  `BTserial.println("AT+ORGL");` // Resets the chip to its original settings

  `Serial.println("24%---");`

  `delay(100);`

  `BTserial.println("AT+INIT");` // Create new library to store data

  `Serial.println("48%-----");`

  `delay(100);`

  `BTserial.println("AT+ROLE=1");` //Set the hc-05 module to master mode

  `Serial.println("73%---------");`

  `delay(100);`

  `BTserial.println("AT+INQM=1,10,5");` // Set inquiring settings to RSI mode (=1), scanning 10 devices (=10), within ca 5 seconds (=5)

  `Serial.println("95%-------------");`

  `delay(100);`

  `Serial.println("100%--------------");`

  `Serial.println("DONE");`

  `Serial.println("searching initialized");`

  `BTserial.println("AT+INQ");`// Command for searching bluetooth devices.

`}`

### Create continuous communication between BTserial and Serial port
Within the `void loop ()` paste the following code:

`void loop (){`
   `if (Serial.available()){ //if arduino send something > send to BT

      `BTchar = Serial.read();`

      `BTserial.write(BTchar);`

   `}`

   `if (BTserial.available())` //if BT send soemthing > send to Arduino

   `{`

      `BTchar = BTserial.read();`

      `Serial.write(BTchar);`

`}`