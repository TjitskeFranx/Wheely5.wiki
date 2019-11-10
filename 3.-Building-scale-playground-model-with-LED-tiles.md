This bit describes the hardware and software for the `small-scale playground` part as explained in '[how to build the prototype](https://github.com/TjitskeFranx/Wheely5/wiki/How-to-build-the-prototype)'. It describes how to code the 'LED's & buttons as miniature-tiles' system that can be linked to the '[Bluetooth detection code ](https://github.com/TjitskeFranx/Wheely5/wiki/Building-a-beacon-wheelchair-recognition-circuit-with-the-HC-05-Bluetooth-module-and-Arduino)' and to the real sized tile that is essentially just another 'button within the small-scale playground part (see hardware flow underneath). 
![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/Architecture-hardware-part.jpg)

## What it does
You should be able to click all miniature-tiles (`led's` with `buttons` underneath) on a map of a playground to steal it from one team to another. The tile should thus go from `red` to `blue` or vice versa. When the team colour changed, it should be temporarily `blocked`: `blink` for a bit, indicating you cannot steal it back straight away. 
There should also be one `'real-sized tile'` that is linked to one tile on the `'small scale playground'`. If a wheelchair drives over this tile, the led should be `frozen` (i.e. changing team with slightly different colour and being `blocked` for a longer amount of time). 

small scale playground:
![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/playground%20overview.jpg)

real-size tile:
![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/real%20size%20tile.jpg)

## Hardware
### What you will need
* Grove system chainable RGB's LED's x 5
* Grove system push buttons x 5
* Adafruit neopixel ledRing x 1
* Grove connector cables X 10

### Circuit
![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/LEDoverview.jpg)

## The code:
### initializing:
First, we need to include the right libraries for this code.
```
#include <Adafruit_NeoPixel.h> //Library to use the ledRing
#include <AceButton.h>  //library to make the buttons run smoothly
using namespace ace_button; 
#include <ChainableLED.h> //library to use the leds
```
Then we will declare the variables we are going to use in this code. We use `#define` for values that will stay constant to use fewer data. These are the ones we need:
````
#define LED_PIN  4 //pin to connect ledRing
#define PIXEL_COUNT 16 //amount of leds in ledRing
#define generalCooldown 50 //cooldown time in which you can't re-press a button.

#define RingId 4 //ID of the button that is in the real-sized tile
#define RestartId 5 //ID of the button that restarts the game

int redScore=3; //the initial score of the red & blue team. This could be random.
int blueScore=2;
const uint8_t NUM_TILES = 6; //the amount of buttons in the script. Keep in mind that 
                               one button is for the real-sized tile and one for the 
                               restart
boolean wheelyInRange = true; //this variable will be controlled in the Bluetooth code
`````

Up next, we declare all the functions we are going to use. We will discuss them later.
```
void checkCooldown(int id);
void updateRing(int team, uint32_t lightI, boolean WP);
void displayLight(int id, int team, float lightI, boolean WP);
float calculateBrightness(int isteps, int icooldown, boolean WP);
void handleEvent(AceButton* button, uint8_t eventType, uint8_t buttonState);
void restartGame();
`````
Finally, we initialize an array of buttons and corresponding Leds. The ledstrip object is also created.
```
ChainableLED leds(6, 7, NUM_TILES); 
Adafruit_NeoPixel strip(PIXEL_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800); //ledRing

struct Info { //every Tile will have the following info:
  const uint8_t buttonPin; //which pin the button is
  int cooldown; //what time the button is 'blocked' before it can be clicked again
  int timeAfterClick; 
  int tileTeam; //red(1), blue(2) or neutral(0)
  float lightI; //light insity of LED
  boolean wheelyPower; //if the wheelchair 'froze' the Tile
};

Info INFOS[NUM_TILES] = {
  {A2, generalCooldown, generalCooldown, 1, 255, false}, //id=0
  {A4, generalCooldown, generalCooldown, 1, 255, false}, //buttonpin, cooldown, timeAfterClick, teamTile, lightI, Wheelypower
  {A6, generalCooldown, generalCooldown, 2, 255, false},
  {A8, generalCooldown, generalCooldown, 2, 255, false},
  {A0, generalCooldown, generalCooldown, 1, 255, false}, //LedRing, ''real-size Tile'
  {A12, 10, 10, 0, 0, false},                          //Restart button, no real tile

AceButton buttons[NUM_TILES]; //create the button objects, called 'buttons'
````
We need to just do a few things more in the setup
```
void setup() {
  delay(1000); // some microcontrollers reboot twice so dealy is needed
  Serial.begin(38400);

  for (uint8_t id = 0; id < NUM_TILES; id++) { //for every button, initialize button
    pinMode(INFOS[id].buttonPin, INPUT_PULLUP); 
    buttons[id].init(INFOS[id].buttonPin, LOW, id); 
    leds.setColorRGB(id, 0, 0, 0); //turn LED's off
  }
  //initiate the event handler so we can call event ''button clicked'' later
  ButtonConfig* buttonConfig = ButtonConfig::getSystemButtonConfig();
  buttonConfig->setEventHandler(handleEvent);
  buttonConfig->setFeature(ButtonConfig::kFeatureClick);


  //initialize the LedRing
#if defined(__AVR_ATtiny85__) && (F_CPU == 16000000)
  clock_prescale_set(clock_div_1);
#endif
  strip.begin();           // INITIALIZE NeoPixel strip object (REQUIRED)
  strip.show();            // Turn OFF all pixels ASAPs
  strip.setBrightness(100); 
  Serial.println("setup(): ready");
}
````
### The loop
In short, this is what the program should continuously do. These functions will be explained in more detail later. In short, for every Tile, the system will always check if the buttons are pressed and if they are 'ready to be pressed' (`checkCooldown(id)`). With more processing heavy functions, it only checks or every 2 steps otherwise the system becomes to slow and the buttons will not detect presses anymore.

```

void loop() {
    for (int id = 0; id < NUM_TILES; id++) {
      //functions that are checked every step
      buttons[id].check();
      checkCooldown(id);
      
      //heavy functions that are checked every 2 steps because otherwhise the system gets to slow
      if(millis()%2==0){
        displayLight(id, INFOS[id].tileTeam, INFOS[id].lightI, INFOS[id].wheelyPower);
        updateRing(INFOS[RingId].tileTeam, INFOS[RingId].lightI, INFOS[RingId].wheelyPower);
     }
    }
} //end of loop
````
### If a button is pressed! 
When a button is pressed, the system checks if the `cooldown` is over (if the button is not blocked anymore). Then it will check what team the tile belonged to before, will change its color accordingly, and will update the score of red & blue. When the button of the 'real-size' tile is pressed by someone in a wheelchair, the tile will be ''frozen''. (blocked for longer and with a different colour).

```
void handleEvent(AceButton* button, uint8_t eventType, uint8_t buttonState) { 

  uint8_t id = button->getId(); //which button is pressed?

  if (eventType == AceButton::kEventPressed) { //if button PRESSED

    if (INFOS[id].timeAfterClick == INFOS[id].cooldown) { //if button not blocked
      INFOS[id].timeAfterClick = 0; //reset cooldown timer


      //what happens when?
      switch (INFOS[id].tileTeam) {
        case 1: //red team
          INFOS[id].tileTeam = 2; //goes from red to blue
          blueScore++;
          redScore--;
          INFOS[id].cooldown = generalCooldown; //reset cooldown again
          break;
        case 2: //blue
          INFOS[id].tileTeam = 1; //goes from blue to red
          blueScore--;
          redScore++;
          INFOS[id].cooldown = generalCooldown;
          break;
        case 0: //neutral
          INFOS[id].tileTeam = 2; //goes from neutral/off to blue.. 
          INFOS[id].cooldown = 1; //...but allows for clicking again straight away to make it red again
          blueScore++;
          communicateScore();
          break;
      } //switches
      communicateScore();
      
      if (id == RestartId) { //restart when restart button is pressed
        restartGame(); 
      }
      else if(id==RingId){  //when the button of the real-size tile is pressed
        //here the code from the BT code will be placed which checks if the person is 
        //..in a wheelchair or not by scanning if it sees the BT beacon when pressed.

      }
      
    } 
  }
}
````
### other functions, explained briefly:
This is the function for blocking/unblocking the buttons
````
void checkCooldown(int id) { //handles cooldown system
  if (INFOS[id].timeAfterClick < INFOS[id].cooldown) {
    INFOS[id].timeAfterClick++;
    
    //the brightness of the leds is a function of how long the buttons have been blocked
    INFOS[id].lightI = calculateBrightness(INFOS[id].timeAfterClick, INFOS[id].cooldown, INFOS[id].wheelyPower);

    //if ready
    if (INFOS[id].timeAfterClick == INFOS[id].cooldown) { //when the timer runs out> unblock the button
      Serial.println("READY button:");
      INFOS[id].lightI = 255; //...and make the leds brightly lit again.
      if (id == RingId) {
        INFOS[RingId].wheelyPower = false;
        INFOS[RingId].cooldown = INFOS[RingId].timeAfterClick = generalCooldown; //reset 'frozen tile' also.
      }
    }
  }
}
````
There is also a colour for updating the simple chainable leds:
```
void displayLight(int id, int team, float lightI, boolean WP) {  //WP stands for wheely power
  switch (team) { //for all model LED's
    case 1: //red team
      //if WheelyPower = on (i.e. when tile is frozen), change the colour slightly)
      leds.setColorRGB(id,  lightI, (WP *(lightI/8)), 0); light slightly different
      break;
    case 2: //blue team
      leds.setColorRGB(id,  0, (WP *(lightI/4)), lightI);
      break;
    case 0: //neutral team (off)
      leds.setColorRGB(id, 0, 0, 0);
      break;
  }
}
````
In a similar way, we need to update the ledRing also. These functions are not combined because it contains two `for loops`. This would have made the system slower.
```
void updateRing(int team, uint32_t lightI, boolean WP) { 
  for (int i = 0; i < PIXEL_COUNT; i++) { // For each pixel in strip...
    switch (team) {
      case 1: //red
        strip.setPixelColor(i, strip.Color(lightI,   (WP *(lightI/8)), 0)); 
        break;
      case 2: //blue
        strip.setPixelColor(i, strip.Color(0,   (WP *(lightI/4)),   lightI)); 
        break;
      case 0: //neutral
        strip.setPixelColor(i, (0, 0, 0));
        break;
    }
    strip.show();  //strip needs to be updated in order to show changes
  }
}
````
...And we want to play around with the brightness of the led to create a smooth blinking effect. This brightness is a function of how long the led has been 'blocked'. (see `void checkCooldown(int id) `) and it returns the brightness.
```
float calculateBrightness(int isteps, int icooldown, boolean WP) { 
  //converts TimeAfterClick to a Brichtness function
  int a = isteps % (5 + WP * 5); //make it blink slower when Tile is Frozen (if WP=true)
  int b = map(a, 0, 20, 0, 255); //brightness should be between 0-255
  return b;
}
````
Finally, we also want to be able to restart the game! This is pretty straightforward code: 
```
void restartGame() {
  for (uint8_t id = 0; id < NUM_TILES; id++) { //in this case, every team or power is reset to default
    INFOS[id].tileTeam = 0;
    INFOS[id].cooldown = generalCooldown;
    INFOS[id].timeAfterClick = generalCooldown;
    INFOS[id].wheelyPower = false;
  }
  Serial.println("Full Game restart");
}
````


