Manually operated encoders typically generate  quadrature output which consists of two rectangular signals which are phase shifted by 90°.
<br><br>
<img src="image/quadrature.png" alt="quadrature signal" width=500 >
<br><br>
Each edge of the two phases can be used to generate a count pulse. I.e. one gets 4 counts per signal period. The rotation direction defines if phase A or phase B is leading.


The graph above shows that at each transition only one signal changes its state. Or, for a mechanical encoder: only one switch is operated. Counting algorithms take advantage of this fact and, if implemented correctly, can provide an absolutely bounce free encoder position. Basically this works since at a transition only one switch is operated and will bounce. The other one has a stable state. Thus, the counter interprets the bouncing as rapid up/down counts but after the bouncing stops it will always end up at the correct position. Libraries like the standard [Encoder library](https://github.com/PaulStoffregen/Encoder) do exactly this.
<br><br>
<img src="image/bounce1.png" alt="bouncing" width="500">
<br><br>
At a first glance it looks like it is necessary to not miss any of the bounce pulses to get the correct result. Some libraries therefore use pin change interrupts to make sure to catch all bounce pulses. Actually, catching all bounce pulses is not necessary at all. Here a simple argument: Missing a bounce transition is obviously the same as erasing the transition in the graph above. If you do that and sum up the new +/- 1 steps you will still end up with a total count of +1 after the bouncing.

### Interrupt based algorithms vs polling algorithms

Since we don't need to catch all bounce transitions, we can as well poll the quadrature signal at a fixed rate. As long as we can make sure to poll the signal with more than twice the maximal count rate (not bounce rate) we will always get the correct position after the switches stopped bouncing. 

As always, both methods have advantages and disadvantages: Interrupt based algorithms need to handle a lot of calls during the bouncing period. This means hundreds of interrupts might be generated at each transition of the quadrature signal. Especially for slow processors and cheap encoders this can generate a high load which is not really predictable. However, when the encoder is not operated no load is generated at all . Polling algorithms always generate a processor load. But this load is predictable since does not change while operating the encoder. Also it normally is not very high since a poll rate of a few kHz is usually sufficient for manually operated encoders. Additionally the polling algorithm can easily handle multiplexed encoders. The main disadvantage obviously is, well, that you need to poll.\
The EncoderTool uses the polling approach.











