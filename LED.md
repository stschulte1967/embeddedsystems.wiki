# LED

The light emiting diode, is probably the easiest feedback component you can get. Unfortunately it is not the easiest to handle. You cannot connect a LED directly to the output of the Arduino. There is something called a voltage drop which depends on the color of the LED and is normally between 1.2V and 3.0V. Together with the forward current (a value between 20mA for normal LED and 50mA for a infrared one), you can use Ohms law to calculate the required resistor to connect the LED to an output port of the Arduino. The output voltage of the Arduino pins is 5V and you can sink up to 40mA through the pins.

As an example assume a voltage drop of 2V, so for a normal LED you need a resistor of (5V-2V)/20mA = 3V/0.02A = 150 Ohm. The next standard value is 220 Ohm.   

