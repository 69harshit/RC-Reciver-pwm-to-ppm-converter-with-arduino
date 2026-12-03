# RC-Reciver-pwm-to-ppm-converter-with-arduino
A PWM to PPM converter takes multiple individual PWM channel wires from a standard RC receiver and combines them into a single PPM signal wire for a flight controller


How It Works

• PWM (Pulse Width Modulation): Uses one signal wire per channel (usually 1000–2000 µs pulses). Great for individual servos or ESCs, but bulky when wiring many channels to a flight controller.
• PPM (Pulse Position Modulation): Packs all channels sequentially into a single signal line (plus power and ground).
• Conversion: A small microcontroller reads each incoming PWM channel and outputs a combined PPM stream


Why Use One

• Cleaner wiring: Cuts down a tangle of receiver cables to a single signal wire going to the flight controller.
• Reuses older gear: Lets you use a standard PWM receiver with a flight controller that prefers or requires PPM input
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

8 channel PWM to PPM converter for RC use. 

# start with:
* an Arduino with a Atmega328 or 328p chip on it. 
* IDE to program the chip with this code.

How:?
* Used Arduino IDE to program this firmware onto the Arduino chip.
* Connect upto 8 RC PWM input signals so that the wires go to:
     red = 5v
     black = GND or 0V pin on arduino
     white = PWM signal pins, these connect to D0,D1,D2,D3,D4,D5,D6,D7

* Connect the PPM output so that the wires go to:
     red = 5v
     black = GND or 0V
     PPM out = D10 

Done! 

TIPS:  
* any channel that you don't connect a PWM input on, will emit a default value ( which is 1500 for all channels excpt throttle, which is 1100.
* disconnecting any channel after booting will cause the system to use the last-known-position of the input, until a good signal returns.
* D0 and D1 are also used by the Serial Programmer/bootloader.   You can not reprogram this unit with PWM inputs still connected to D0 and D1, unplug unit from PWM sources before re-programming.
* THis is not a "failsafe" unit, if has no failsafe functionality.
* If this code causes your expensive toys to crash, or worse, it's your fault for being a bad person, so you should be nicer, as karma's a bitch. 
* Not my fault.  none of it.   I love you too, now go away.

* also hex file and flash tool is avaiable


---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#ALSO SBUS TO PWM AND PWM TO SBUS ENCODER FILES AVAIABLE
