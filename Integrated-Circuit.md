**Integrated Circuit**

The integrated circuit involved is used to allow for usage and amplification of output of an LED and buzzer powered through an Arduino that is reading input from an HC-SR501. The components used are described below:

1. _Two NPN Transistors_
 
- The transistors allow to amplify the voltage into both the buzzer and the LED. This is required because the Arduino pins won't produce proper voltage for a bright enough LED nor a loud enough buzzer. The transistors overcome this by regulating 0V and 5V in to each component through waiting for the Arduino to enable pins 9 (LED) and 10 (Buzzer).

2. _One Active Piezo Buzzer_

- The buzzer waits for the signal to be HIGH from the HC-SR501, then plays a high tone. This replicates an alarm going off in a motion detection system to alert of intrusion. 

3. _One Red LED_

- The LED waits for the signal to be HIGH from the HC-SR501, then flashes bright red. This replicates an alarm going off in a motion detection system to alert of intrusion. 

4. _One 1k Ohm Resistor_

- The resistor is used to protect over-current.

5. _One Arduino Uno_

- The Arduino is the microcontroller for the entire system. It allows for the flow of logic to occur, enabling flow from PINs when reading inputs. It is the system control. The pins used are digital 9 & 10 for components, various 5Vs for voltage, GND for grounding, and analog A0 for the sensor. See the image for more description.

6. _One HC-SR501_

- This sensor is used to detect motion. It acts an input into the microcontroller using passive infared technology. It sits LOW (0) until motion occurs and outputs HIGH (1). This makes its implementation into systems quick and easy. See Midterm_Presentation for more.

7. _Variety of Wires_

- Flow of current/voltage through IC/Microcontroller/Sensor.

Image of No Motion Detected:
![No_Motion_Detected](https://github.com/Frederick-Levins/ECE484-PRJ-PIRSENSOR/assets/82481374/3df891ae-50ff-42fa-86c4-375b081ae536)

Image of Motion Detected:
![Motion_Detected](https://github.com/Frederick-Levins/ECE484-PRJ-PIRSENSOR/assets/82481374/51ca118d-03fd-4f36-a98c-05f6db10ae36)


It is important to note the change in states, one is armed and the other is disarmed. It is also important to recognize wiring, especially how the base of the transistors receive the pin outs.
