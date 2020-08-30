## Namespace

The EncoderTool uses the namespace `EncoderTool` to prevent clashes with commonly used symbol names like `Encoder`. Thus, you can either use fully qualified names: 
```c++
#include "EncoderTool.h"

EncoderTool::Encoder encoder;  // <-- Fully qualified name
//...
```
or, alternatively, you can import all symbols from the EncoderTool namespace with a `using namepsace EncoderTool` statement:
```c++
#include "EncoderTool.h"
using namespace EncoderTool;

Encoder encoder;  
//...
```

## Construction
### Directly connected encoders

```c++
//...
EncoderTool::Encoder enc1, enc2, enc3, enc4;

void setup()
{
    enc1.begin(0, 1);                                 // A=0, B=1, default count mode quarter (4 counts per detent)
    enc2.begin(2, 3, CountMode::half);                // A=2, B=3, count mode half (2 counts per detent)
    enc3.begin(4, 5, posDisp);                        // A=4, B=5, uses callback posDisp, default count mode
    enc3.begin(6, 7, posDisp, CountMode::quarterInv); // A=5, B=6, uses callback posDisp, count mode quarterInv (common VCC instead of common GND)
    //...
}

```

### Multiplexed encoders
#### 74165 Shift registers
```c++
//...
constexpr unsigned cnt =    6; // number of attached encoders (daisy chain shift registers for more than 8)
constexpr unsigned QH_A =   0; // output pin QH of shift register A
constexpr unsigned QH_B =   1; // output pin QH of shift register B
constexpr unsigned pinLD =  3; // load pin for all shift registers)
constexpr unsigned pinCLK = 4; // clock pin for all shift registers
                               // 74165 datasheet: http://www.ti.com/product/SN74HC165

EncPlex74165 encoders(cnt, pinLD, pinCLK, QH_A, QH_B, CountMode::quarterInv);

void setup()
{
    encoders.begin();
    //...
}
```
#### CD4067 based multiplexers
```c++
//...
constexpr unsigned cnt =  16; // number of attached encoders
constexpr unsigned S0 =    0; //address pin 0
constexpr unsigned S1 =    1; //...
constexpr unsigned S2 =    2; //...
constexpr unsigned S3 =    3; //address pin 3
constexpr unsigned SIG_A = 4; //output pin SIG of multiplexer A
constexpr unsigned SIG_B = 5; //output pin SIG of multiplexer B
                              //breakout:  https://www.sparkfun.com/products/9056
                              //datasheet: https://www.ti.com/lit/gpn/CD74HC4067

EncPlex4067 encoders(cnt, S0, S1, S2, S3, SIG_A, SIG_B);

void setup()
{    
    encoders.begin();
   //...
}
```

#### Accessing the multiplexed encoders
TBD

## Getting and setting the position counter value
TBD

## Attaching callbacks
TBD

## Setting the count mode
TBD

## Limiting the position counter
TBD







