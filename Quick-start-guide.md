## Installation

The library is listed in the Arduino library manager and can be downloaded from there. 

## First test

The following code shows how to use the library with a standard  (x1 type) mechanical encoder directly connected to digital pins. 

![Simple Encoder 1](image/simpleEnc1.png)

We connect the encoder phases A and B to pins 0 and 1 and ground the common encoder pin. For this first test we use the internal pull up resistors of the Teensy to hold the pins high if the encoder switches are open. 

To read out the encoder we use the following code

```c++
#include "EncoderTool.h"
using namespace EncoderTool;

Encoder encoder;            // simple directly connected encoder

void setup()                 
{
    encoder.begin(0,1);     // Pins 0 and 1, use standard configuration
}

elapsedMillis stopwatch = 0; 

void loop()
{
    encoder.tick();          // call tick as often as possible (2 - 5kHz should be enough)
 
    if(stopwatch > 250)      // print value every 250ms
    {
        int p = encoder.getValue();  // get current value
        Serial.println(p);
        stopwatch = 0; 
    }
  }
```

You can restrict the encoder values to some arbitrary interval: 
```c++
\\...
    encoder.setLimits(0,24); 
\\...
```
In this case the encoder will stop up counting if the value is 24 and stop down counting if the value is 0. 

You can apply cyclic limits. I.e. the value will wrap at the upper or lower bounds: 

```c++
\\...
    encoder.setLimits(0,8,true); 
\\...
```
I.e. the value will wrap to 0 if your current value is 8 and you count up and it will wrap to 8 if your current value is 0 and you count down. 

You can also attach callbacks: 
```c++
#include "EncoderTool.h"
using namespace EncoderTool;

Encoder encoder;            // simple directly connected encoder

void showValue(int value, int delta)
{
    Serial.printf("value: %d delta:%d \n" value, delta);
}


void setup()                 
{
    encoder.begin(0,1);     // Pins 0 and 1, use standard configuration
    encoder.attachCallback(showValue);
}

elapsedMillis stopwatch = 0; 

void loop()
{
    encoder.tick();          // call tick as often as possible (2 - 5kHz should be enough)
}
```

The EncoderTool will invoke the callback on any change of the current value. It will pass in the current value and the difference to the last value. 





