# Building a beacon wheelchair recognition circuit with the HC-05 Bluetooth module and Arduino

In this part of the Plug and Play testcode we explain in more detail how our tile can recognize if its pressed by a wheelchair or a regular foot. This way we can put the tile in a special modus state when it recognizes it is pressed by a wheelchair. In the image below you can see which parts of our prototype we tackle here:

![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/Bluetooth%20module/Architecture_bluetooth-05.jpg)

## What you need
* Arduino Mega
* HC-05 Bluetooth module
* Switch push button
* 10K Ohm resistor
* Breadboard



![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/Bluetooth%20module/Circuit%20building.PNG)


## The code

The following steps describe how you can setup a wheelchair recognition function when the tile is pressed. The full code you can find over here.

### Step 1: Create a second serial port for the hc-05 chip
Since the hc-05 module contains a chip with its own functions, we need to create an extra serial port for the hc-05 called `BTserial` in order to communicate the code from the Arduino to the hc-05 and the other way around. For this you need to install the SoftwareSerial library and paste the following lines on top of your code:

```
#include <SoftwareSerial.h>

SoftwareSerial BTserial(18, 19); // RX | TX
```

### Step 2: Initializing the hc-05 chip for scanning Bluetooth devices
Paste the following line in your code. While running the code for the first time, you set both serial port on a 38400 baudrate, since the hc-05 chip runs on a 38400 baudrate. 

```
//BT communication
char BTchar = ' '; //data that starts out empty


//--------FUCTIONS-------------
//--------------BT communication
void setupBTSerial();

//_______________________________________________________________________________________


void setup() {

  Serial.begin(38400);

  Serial.println("setup(): begin");

  setupBTSerial();

  Serial.println("setup(): ready");
}

```

Then place the `setupBTSerial()` function at the bottom of your code. This contains some steps for initializing the hc-05 chip, in order to make sure that it is set for the right setting to scan devices and have new library to save data. Once opening the serial, you get several `OK`s returned whenever a AT command is fullfilled succesfully. Don't worry if the `AT+INIT` will return an `ERROR(17)`. This only means that the library is already initialized and does not do any harm on the performance of the code an can be ignored. 

```
void setupBTSerial() {

  BTserial.begin(38400); //Create the second serial port of the hc-05 chip at pin 10 RX en pin 11 TX
  
  BTserial.println("AT");  //First AT command should always be "AT" in order to enter AT-mode
  Serial.println("10%--");
  delay(100);

  BTserial.println("AT+ORGL"); // Resets the chip to its original settings
  Serial.println("24%---");
  delay(100);

  BTserial.println("AT+INIT"); // Create new library to store data
  Serial.println("48%-----");
  delay(100);

  BTserial.println("AT+ROLE=1"); //Set the hc-05 module to master mode
  Serial.println("73%---------");
  delay(100);

  BTserial.println("AT+INQM=1,10,5"); // Set inquiring settings to RSI mode (=1), scanning 10 devices (=10), within ca 5 seconds (=5)
  Serial.println("95%-------------");
  delay(100);

  Serial.println("100%--------------");
  Serial.println("DONE");
  Serial.println("searching initialized");
  BTserial.println("AT+INQ");// Command for searching bluetooth devices.
}
```

### Step 3: Create continuous communication between BTserial and Serial port
Within the `void loop ()` paste the following code:
In order to communicate from the Arduino to hc-05 chip, paste the following code in the `void loop()`. It sends characters one for one from on serial to the other. 
```
void loop (){
   if (Serial.available()){ //if arduino send something > send to BT
      BTchar = Serial.read();
      BTserial.write(BTchar);
   }

   if (BTserial.available()) { //if BT send soemthing > send to Arduino
      BTchar = BTserial.read();
      Serial.write(BTchar);
}
```
### Step 4: Test AT+INQ command through Serial Monitor
The code we have untill now, is the most basic code you can run in order to send AT commands manually to the hc-05 from your PC by opening the Serial Monitor and enter a specific AT command. `AT+INQ` will give the following results:


### Step 5: Link AT+INQ command with push button
Now we have the basic code up and running, we want to convert it to our playground situation. Our goal is to once the tile is pressed, the hc-05 automatically scans for Bluetooth devices and see if our wheelchair's beacon is somewhere nearby. The following steps show how you can integrate a button, which represents the tile press and acts like an `AT+INQ` command prompt. On top of your code, define your `buttonPin` which is connected to pin 2 and `ButtonState` which is in the beginning low.

```
//BT communication
char BTchar = ' '; //data that starts out empty
int signalStrenght;
String foundDeviceString = String ();
String signalStrenghtHex = String ();

//--------FUCTIONS-------------
//--------------BT communication
void setupBTSerial();
void checkBT();
void CheckBTTime();
int getSignalStrenght(String adress);

//--------------Button communication
int buttonPin = 2;
int ButtonState = 0;

//_______________________________________________________________________________________

void setup() {
  delay(1000); // some microcontrollers reboot twice
  Serial.begin(38400);
  //  setClickDelay(20);

  //  while (! Serial); // Wait until Serial is ready - Leonardo/Micro
  Serial.println("setup(): begin");

  setupBTSerial();

  // Button uses the built-in pull up register.
  pinMode(2, INPUT);

  Serial.println("setup(): ready");
}

```
Then in the top within your `void loop()` function the following code. This code makes sure that as soon you press the button, it sends an AT+INQ command to the hc-05 which starts the initializing process and returns found Bluetooth devices which you can read if you open the Serial Monitor.

```
  ButtonState = digitalRead(buttonPin);

  if (ButtonState == HIGH) { //when button is pressed
    BTserial.println("AT+INQ");
    Serial.println("searching...");
    delay(1000); // wait 1 second
  }

```

### Step 6: Linking Arduino to certain MAC address and RSSI
Once you fire an `AT+INQ` command, the BTserial and the Serial start sending characters to each other one by one. We try to store these lines of code as found devices by putting each character in a string called `foundDeviceString`. Whenever a new line (`\n`) is communicated from the BTserial to the Serial, it actually means that a new device is detected and therefore we empty the foundDeviceString and refill it with the newfound MAC address.

```
  // -- Code for assembling found strings of found MAC addresses---
    if (BTchar == '\n' || BTchar == '+')
    {
      foundDeviceString = ""; //resets?
    }
    if (BTchar != '\n' ) {
      foundDeviceString = foundDeviceString + BTchar;
    }
```
Once the hc-05 is done with fully recognizing a device, we have eventually a string of 31 characters long, which always comes in the following form: +INQ:2234:56:012345,1F1F,FFC1. We cut the first part which contains the found MAC address and compares it with our beacon's MAC address. IF the beacon's MAC address is recognized, the code is then going to check if the signal strength (RSSI) is strong enough, since Bluetooth modules have a range to be recognized within 25 meters, and we don't want the tile to think that it is pressed by a wheelchair while actually being pressed by a child and a wheelchair is nearby. The signal strength is represented in the last four characters of the found device, so we take that part from the string. However RSSI is expressed in hexadecimal, so we need to convert it to decimals in order to see if the RSSI fits in our range to be recognized as a wheelchair. Once the tile is pressed AND the wheelchair is close enough in range, then the tile will recognize it is pressed by a wheelchair and sends a message.

```  
   if (BTserial.available()) { //if BT send soemthing > send to Arduino

    BTchar = BTserial.read();
    Serial.write(BTchar);

    // -- Code for assembling found strings of found MAC addresses---
    if (BTchar == '\n' || BTchar == '+')
    {
      foundDeviceString = ""; //resets?
    }
    if (BTchar != '\n' ) {
      foundDeviceString = foundDeviceString + BTchar;
    }

    //--- end string at 31because then its done
    if (foundDeviceString.length() == 31) {
      Serial.println(foundDeviceString);

      //WHEN RECOGNIZE
      if (foundDeviceString.startsWith("+INQ:" + macAdressDevice)) { //when we recognize
        Serial.println("FOUND WHEELY");
        signalStrenghtHex = foundDeviceString.substring(27); //starts at 27, reads last 4 characters which are signalstrengs
        signalStrenght = getSignalStrenght(signalStrenghtHex);
        Serial.println(signalStrenght);

        if (signalStrenght >= 0) {
          Serial.println("STRONG ENOUGH");
          Serial.println("SUCCES");
        }
        else {
          Serial.println("---> FAIL");
        }

      }
      else {
        Serial.println("NO wheely");
      }
    }
  }
```

Underneath the code you paste the following code within `int getSignalStrenght(String address)` for converting the hexadecimal to decimals for determining the signal strength of the Bluetooth beacon on the detected wheelchair.

```
int getSignalStrenght(String adress) {
  unsigned int strenght = 0;
  int nextInt; //?

  for (int i = 0; i < adress.length(); i++) { //magic
    nextInt = int(adress.charAt(i));
    if (nextInt >= 48 && nextInt <= 57) nextInt = map(nextInt, 48, 57, 0, 9);
    if (nextInt >= 65 && nextInt <= 70) nextInt = map(nextInt, 65, 70, 10, 15);
    if (nextInt >= 97 && nextInt <= 102) nextInt = map(nextInt, 97, 102, 10, 15);
    nextInt = constrain(nextInt, 0, 15);
    strenght = (strenght * 16) + nextInt;
  }
  return strenght + 50; //+50 could be changed to another number, for tweaking the accepted RSSI strength
}
```