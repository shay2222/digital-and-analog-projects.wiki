Welcome to the digital-and-analog-projects wiki!

 There are many specific components needed to create the system for this project. The amount of grounds needed throughout the system is four. The voltage source is a bipolar pulse where the positive side is connected to  a 22k ohms resistor and the negative side to ground.  The 22 k ohms resistor is connected to the BJT or NPN General purpose transistor (BC107BP), this is connected on one side to an AC signal voltage source that has 5 Vpk and 10 kHz and the other side is connected to a resistor with 480 ohms that connected to ground. Between the 480 ohms resistor and the transistor a connection is made that will connect the National Semiconductor (1N4009). The low-pass filter that is made up of a capacitor of 0.1 microFarads and a resistor with 1k ohms and a ground is connected to the semiconductor. There is a voltage out line that will be important for the oscilloscope . The values that the bipolar voltage source should be set to  is 5 V for the positive pulse voltage, 5 V for the negative pulse voltage, 100% for the duty cycle, and 500 Hz for the frequency. 
The oscilloscope will need two channels for this project. The positive of the first channel will be connected to the bipolar voltage source because this is considered the intelligence signal. The negative of this channel will go to ground.  The second channel will have the positive go to Vout, which is the ASK output and the negative will be connected to ground. 

Materials needed for project:
- Multisim software
- 22k Ohms resistor
= 480 Ohms resistor
- 1k Ohms resistor
- 0.1 microFarads Capacitor
- 5V AC voltage source
- 5V / 500 Hz Bipolar pulse voltage source
- BC107BP (NPN General Purpose Transistor)
- 1N4009 (National Semiconductor)

![ask circuit](https://github.com/user-attachments/assets/c9ec7e44-1b05-4099-bca9-900c15e20e99)
