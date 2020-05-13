## Installation

The library is listed in the Arduino library manager and can be downloaded from there. Alternatively, you can clone it directly to your library folder or use the zip files provided at the [releases section of the repository](https://github.com/luni64/EncoderTool/releases).

## First test

Let's see how to use the library with a standard mechanical encoder connected directly to digital pins. For the test we simply connect the encoder phases A and B to pins 0 and 1 and ground the common encoder pin as shown in the following schematic. 

![Simple Encoder 1](image/SimpleEnc1.png)

### Construction and read out

To construct an encoder and periodically read out its value we can use the following code: 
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
This generates the following output if you turn the encoder knob back and forth. 

![Count Output]()

Please note: If you observe strange counting behaviour (jumps, not counting at all etc), this is most probably related to the encoder type your are using. See [[here|Encoder types]] for more information about common encoder types and how to setup the EncoderTool to support them. 

### Limiting encoder output

You can restrict the encoder values to some arbitrary interval: 
```c++
void setup()
{
    encoder.begin(0,1);   
    encoder.setLimits(0,24); 
    \\...
}
```
In this case the encoder will stop counting up if the current value is 24 and stop counting down if its value is 0. If you need cyclic limits, i.e., you want the value wrap around at the upper or lower bounds you can say: 
```c++
\\...
    encoder.setLimits(0,8,true); 
\\...
```
Now the encoder value will wrap to 0 if your current value is 8 and you count up and it will wrap to 8 if your current value is 0 and you count down. 

### Callbacks
You can also attach callbacks to your encoders:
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
    encoder.tick();     // call tick as often as possible (2 - 5kHz should be enough)
}
```
The EncoderTool will invoke the callback on any change of the current value. For your convenience it will pass in the current value and the difference to the last value. 

### Further reading
* [[Information about common types of encoders and how to use them with the Encoder tool|Encoder Types]]
* [[Used algorithms for counting and debouncing|Algorithms]]
* [[How to use various multiplexers to connect your encoders|Multiplexed Encoders]]
* [[Details about the implemented callback system|Callbacks]]





