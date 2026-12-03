# RC-Reciver-pwm-to-ppm-converter-with-arduino
A PWM to PPM converter takes multiple individual PWM channel wires from a standard RC receiver and combines them into a single PPM signal wire for a flight controller


How It Works

• PWM (Pulse Width Modulation): Uses one signal wire per channel (usually 1000–2000 µs pulses). Great for individual servos or ESCs, but bulky when wiring many channels to a flight controller.
• PPM (Pulse Position Modulation): Packs all channels sequentially into a single signal line (plus power and ground).
• Conversion: A small microcontroller reads each incoming PWM channel and outputs a combined PPM stream


Why Use One

• Cleaner wiring: Cuts down a tangle of receiver cables to a single signal wire going to the flight controller.
• Reuses older gear: Lets you use a standard PWM receiver with a flight controller that prefers or requires PPM input
