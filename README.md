Arduino Silence Detector 🔇
A beginner-friendly Arduino project that monitors environmental sound using a KY-038 sound sensor and indicates the noise level with three LEDs.
-----------------------------------------------------------------------------------------------------------------------------------------------
Features

Measures sound variation using the KY-038 analog output.

Green LED: quiet environment.

Yellow LED: moderate noise.

Red LED: loud environment.

Prints the measured sound level to the Serial Monitor.

------------------------------------------------------

Components

Arduino UNO (or a compatible board)

KY-038 sound sensor

1 green LED

1 yellow LED

1 red LED

3 × 220 Ω resistors

Breadboard and jumper wires

Wiring

Component	Arduino pin

KY-038 AO	A0

KY-038 VCC	5V (UNO)

KY-038 GND	GND

Green LED (through 220 Ω resistor)	D8

Yellow LED (through 220 Ω resistor)	D9

Red LED (through 220 Ω resistor)	D10

Connect each LED's short leg to GND. The KY-038 digital output (DO) is not used.

--------------------------------------------------------------------------------

Upload

Open src/silence_detector.ino in Arduino IDE.

Select your board and port.

Upload the sketch.

Open Serial Monitor at 9600 baud.

Adjust quietLimit and noiseLimit for your sensor and room.

-----------------------------------------------------------

How it works

The sketch samples the analog sensor output for 50 ms and calculates the difference between the highest and lowest readings. This is a relative sound-activity indicator, not a calibrated decibel (dB) measurement.

The default thresholds are starting points. Sensor modules vary, so check the Serial Monitor and tune the thresholds.

License
This project is released under the MIT License. See LICENSE.
