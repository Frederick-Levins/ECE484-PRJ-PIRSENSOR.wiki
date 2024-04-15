**Integrated Circuit**

The integrated circuit involved is used to allow for usage and amplification of output of an LED and buzzer powered through an Arduino that is reading input from an HC-SR501. The components used are described below:

1. Two NPN Transistors 

- The transistors allow to amplify the voltage into both the buzzer and the LED. This is required because the Arduino pins won't produce proper voltage for a bright enough LED nor a loud enough buzzer. The transistors overcome this by regulating 0V and 5V in to each component through waiting for the Arduino to enable pins 9 (LED) and 10 (Buzzer).

2. One Active Piezo Buzzer

- The buzzer waits for the signal to be HIGH from the HC-SR501, then plays a high tone. This replicates an alarm going off in a motion detection system to alert of intrusion. 

3. One Red LED

- The LED waits for the signal to be HIGH from the HC-SR501, then flashes bright red. This replicates an alarm going off in a motion detection system to alert of intrusion. 

4. One 1k Ohm Resistor

- The resistor is used to protect over-current.

5. One Arduino Uno

- The Arduino is the microcontroller for the entire system. It allows for the flow of logic to occur, enabling flow from PINs when reading inputs. It is the system control. The pins used are digital 9 & 10 for components, various 5Vs for voltage, GND for grounding, and analog A0 for the sensor. See the image for more description.

6. One HC-SR501

- This sensor is used to detect motion. It acts an input into the microcontroller using passive infared technology. It sits LOW (0) until motion occurs and outputs HIGH (1). This makes its implementation into systems quick and easy. See Midterm_Presentation for more.

7. Variety of Wires
![Motion_Detected](https://github.com/Frederick-Levins/ECE484-PRJ-PIRSENSOR/assets/82481374/1c99673d-bf07-4952-84e9-112f7ca02fa4)

- Flow of current/voltage through IC/Microcontroller/Sensor.

