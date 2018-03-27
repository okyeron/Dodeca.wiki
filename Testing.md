## Power Bus Tests

Before you put the teensy back in, its a good idea to do some basic power bus tests, the tab of the 7805 regulator is at ground, and a handy place to measure from. check the continuity of the “+” pin of the rectifier to pin 4 of each TL074 check the continuity of the “-” pin of the rectifier to pin 11 of each TL074 make sure there is no continuity between + and ground, - and ground. (if you use a meter with continuity beeper, it may beep briefy as the capacitors charge)power up and check that there is + approximately +11.4v on the + side of the rectifier output. -11.4v on the negative side. (careful you dont short those 2 pins while measuring) 5v on the output of the regulator, (bottom pin when viewed as the resistor and capacitor diagrams above)

`picture of board with voltages`

If everything is good, then install the teensy, and you should be ready to go!

Most of the dodeca programs on github have a LED test sequence at startup. Note, the LED on output 2 appears dimmer than the others at low note numbers, because it uses the output of the teensy DAC instead of PWM. Its not a build fault. Send higher note values and it should be brighter.