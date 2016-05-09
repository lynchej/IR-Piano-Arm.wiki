###Core Design
At the center of the IR Piano Arm is the original Piano Arm. In terms of the structure of the piano playing piece, the current design is the same as the original design. Instructions for creating this design can be found at my [Piano Arm](https://github.com/lynchej/Piano-Arm). Below is an image of the arm design.

![PianoArm2](http://i.imgur.com/jABRpyr.jpg)

###Additions
The changes made in this addition to the Piano Arm are adding IR features to the design. One of the issues with the original design was that it was difficult for a single person to use, as the person would need to both start the program and hold down the Piano Arm. What the addition of IR means is that now a person can activate the Piano Arm from a distance, allowing the focus to be on observing it play. Below is the circuit image for the IR system:

![IR Circuit](http://i.imgur.com/9Q66nHZ.jpg)

###Components
The components for this circuit are fairly straight forward. The first component is an IR Receiver. For this project, I used the TSOP38238, though any IR Receiver can be used as long as it is used correctly.

![TSOP38238](http://i.imgur.com/AMiVvsB.jpg)

The most important part to using an IR Receiver is making sure that the pins are used correctly. The IR Receiver has three inputs, Vcc, GND, and the IR signal. It is important to make sure that Vcc and GND are placed in the correct places. **Note: To ensure that the IR Receiver does not get damaged, make sure to check the datasheet.** The output for the IR Receiver is a digital signal sent to the arduino. This signal can then be translated to the IR Piano Arm.