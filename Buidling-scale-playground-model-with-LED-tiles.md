# Building a scale playground model with LED-tiles

![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/LEDoverview.jpg)

## What you need:
* Grove system chainable RGB's LED's x 5
* Grove system push buttons x 5
* Adafruit neopixel ledRing x 1
* Grove connector cables X 10

## The code:
# initializing:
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
#The loop
In short, this is what the program should continiously do. These functions will be explained in more detail later.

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




