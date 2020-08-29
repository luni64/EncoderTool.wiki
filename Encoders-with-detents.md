Manually operated encoders often have mechanical detents to give a tactile feedback to the user. Commonly the detents are placed to be synchronized with one period of the quadrature signal. 

Most often the detents are placed at rotational positions where both switches are open. 

<br><br>
<img src="image/detents.png" alt="quadrature signal" width=450 >
<br><br>

Therefore the standard counting algorithm would return a change of 4 counts between detents. The advantage of this configuration is that at the stable detent position both switches are open and no current flows through the pull up resistors. The disadvantage is that you can only use one quarter of the generated pulses. 

You can also find encoders which place their detents at every second count pulse. The advantage is the increased resolution, the disadvantage is that at the detent position always one switch is closed. 

<br><br>
<img src="image/detents.png" alt="quadrature signal" width=450 >
<br><br>