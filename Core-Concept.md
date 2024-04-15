**Idea**
The idea is defining, proposing, and building an alarm system (LED and Buzzer) interfacing a HC-SR501 PIR motion detector sensor to an Arduino Uno. This is to enable knowledge and skills development, first-hand experience with low level programming, create a directory for chips in combination with the whole class, and to receive points for the midterm assignment in ECE 484 at Miami of Ohio.

**Workflow**
The workflow followed a simple path of development described below:

1. Researching and understanding the HC-SR501 PIR sensor to enable deep understanding and eventual application, see Midterm_Presentation for more in-depth analysis

2. Develop Arduino based code to ensure proper functionality of chip, as well as have a baseline for programming logic, see Original_Arduino.ino for code

3. Convert Arduino code (2) to workable, low-level C that can interact with the AVR flow, see PIR.c for final code

4. Test integration of code, IC, and AVR flow, see compile_script.py for compilation and interaction with AVR
**Needs**

5. Ensure workable logic and structure through repeated testing, see videos linked at start of WIKI
