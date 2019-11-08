# Building a scale playground model with LED-tiles

![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/LEDoverview.jpg)

## What you need:
* Grove system chainable RGB's LED's x 5
* Grove system push buttons x 5
* Adafruit neopixel ledring x 1
* Grove connector cables X 10

## The code:
First, we need to include the right libraries for this code.
`
#include <Adafruit_NeoPixel.h> //Library to use the ledRing

#include <AceButton.h>  //liberary to make the buttons run smoothly
using namespace ace_button; //liberary to use the leds
`

