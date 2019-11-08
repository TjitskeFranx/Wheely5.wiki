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

```
#include <SoftwareSerial.h>

SoftwareSerial BTserial(10, 11); // RX | TX
```

### Step 2: Initializing the hc-05 chip for scanning bluetooth devices

```
void setup() {

    Serial.begin(38400);
    Serial.println("setup(): begin");

    setupBTSerial();
}
```

Then place the `setupBTSerial()` function at the bottom of your code.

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


### Step 5: Link AT+INQ command with push button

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

```  
    //--- end string at 31because then its done
    if (foundDeviceString.length() == 31) {
      Serial.println(foundDeviceString);
  
      //WHEN RECOGNIZE
      if (foundDeviceString.startsWith("+INQ:64B0:A6:A09F78")) //when we recognize
      {
        Serial.println("FOUND WHEELY");
        signalStrenghtHex = foundDeviceString.substring(27); //starts at 27, reads last 4 characters which are signalstrengs
        signalStrenght = getSignalStrenght(signalStrenghtHex); //Converting the hexidecimals representing RSSI to decimals
        Serial.println(signalStrenght); //Printing RSSI as decimals, used for tweaking acceptable RSSI for signaling wheelchair
  
        if (signalStrenght >= 0) {
          Serial.println("STRONG ENOUGH");
          Serial.println("SUCCES");
          INFOS[RingId].cooldown=300;   //Access code using wheelchair super power 'freeze'
          INFOS[RingId].wheelyPower=true; //Change color tile
          BTCheck=false;
        }
        else {
          Serial.println("---> FAIL"); //Wheelchair beacon was detected by hc-05, however the signal strength was not strong enough
        }
      }

      else {
        Serial.println("NO wheely"); //Wheelchair beacon was not detected at all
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