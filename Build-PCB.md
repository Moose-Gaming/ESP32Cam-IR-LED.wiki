I recommend starting with the 0603 resistors, as it'd be hard to solder them on after placing the LEDs.

## Resistors
1. Start by adding some solder on only one of the resistor pads. Do this for all resistor pads.
<img src="https://github.com/MooseGmaing/ESP32Cam-IR-LED/blob/main/Images/BuildPCB1_1.jpg" width="600" height="400"/>

2. Take one resistor using some tweezers, put your soldering iron on the pre-soldered pad, and place the resistor on top of it (resistors don't have a polarity, so don't worry about that). After that, add solder to the other pad.
<img src="https://github.com/MooseGmaing/ESP32Cam-IR-LED/blob/main/Images/BuildPCB2.jpg" width="480" height="375"/>

3. Double-check that all the connections are good and that no two pads are soldered together!
<img src="https://github.com/MooseGmaing/ESP32Cam-IR-LED/blob/main/Images/BuildPCB3_1.jpg" width="600" height="325"/>

## IR LEDs
1. Place all the LEDs with the longer lead on the right-hand side (the one with `+` marked on the top of the board)
2. After **triple-checking** that the polarity is correct (if not, your LEDs will die), bend the leads to the side as shown.
3. Solder all the leads with a bit of solder.
4. Cut off all the leads' excess with wire cutters. 

## Pin Headers
Before soldering, cut off two 8-pin headers from the 40-pin one with wire cutters, and make sure that the headers aren't damaged after cutting them.

1. Start by placing the pre-cut headers in the holes and soldering one on each.
2. Then, solder the pin on the other side of the header.
3. Continue by soldering the remaining pins (adding flux is recommended).
4. Check if there is too little solder on specific pins and correct them.

## USB Port
You can skip this part if you don't want a USB port and want to use the TP pads to connect a 5V power source directly.

1. Put the port into its slot.
2. Solder the mounting legs using a lot of solder to ensure good contact.
3. Add some flux and start soldering the pins (don't use a lot of solder, so you don't bridge any pins).

## Plugging it in!
Plug the board in and check if everything is working. If it is, you're good to go!

1. Program the ESP32Cam using the MB or an [FTDI Programmer](https://randomnerdtutorials.com/program-upload-code-esp32-cam/)
2. Place it into the headers

You now have an ESP32Cam that can see in the dark!
