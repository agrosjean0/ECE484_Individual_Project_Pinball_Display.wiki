# Welcome!
This report includes images of my project set up with descriptions of the wiring, a design diary of the engineering process, demo videos of the working project, and references used for the project. 
# Set Up
My design consists of two Arduinos utilized for separate purposes, displaying the directions and indicating the results of the gameplay. 

### The Directions Display
The directions display consists of a 16x2 LCD Screen that consistently scrolls to display a given message. It displays 6 steps for the user so that they understand how the game works before gameplay. The wiring can be seen below with its physical look on the machine. 
|    TinkerCad Wiring Diagram     |         Physical Wiring         |
| ------------------------------- | ------------------------------- |
|![tinker1](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/23e6c0c0-ac64-4396-9a8a-211a7f780575)| ![directions](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/ee13a502-5a01-4c9c-9aaf-281a6e9dfe67) |

### The Score Board 
The score board consists of a piezo and 4 digit 7-segment display to indicate results from the playfield to the user.  
|    TinkerCad Wiring Diagram     |         Physical Wiring         |
| ------------------------------- | ------------------------------- |
|![tinker2](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/fa013d2c-d9d0-4fad-9ea6-de05aadda30b)|![score](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/caa1cef7-ef82-4647-85c4-9f04538ed0da)|

4 IR sensors in the playfield can identify motion. These sensors communicate with my controller through I2C communication.
Three of the controllers are "good". These can be found in each of the holes and one is in the ramp on the playfield. When the ball goes in either of these holes or passes the ramp a "good" sound effect is played on the piezo and the score is updated by one. 

![IMG_6391](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/8d491e4b-6c76-4262-ab09-534e981568c1)

The 4th sensor can be found underneath the cover for the drain. When a ball is lost down the drain this sensor sends an update to my scoreboard that the player lost a ball. A "bad" sound effect is played, and the player gets one point. When this sensor is passed three times, the score is reset and the game can begin again. 
![bummer](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/63f540b6-21f5-4acf-81d6-e2da8f268ad3)

# Design Diary  
* 4/4  
     - Beginning design process with directions OLED display. Recognized difficulties with addressing and limited pins.  
* 4/11 
     - Scoreboard code completed to display a value from within the code. 
     - Case statement constructed to construct values 0-9 and default nothing for each digit. 
* 4/18 
     - Attempted communication between the playfield and display controllers using analog pins for values. 
     - Recognized this solution would not work with the number of pins available. 
* 4/25 
     - Communications between the playfield controller and scoreboard completed via I2C.
     - Attempted communication between the playfield and display controllers using UART communication (pin 0 and 1, Rx and Tx).
     - Debugging proved to be difficult due to the inability to use a serial monitor. 
     - Attempted communication between the playfield and display controllers using I2C.
     - Built-in Arduino functions for reading data proved to be fast with enough accuracy to update the display promptly. 
     - No game logic was established but there was a working demo of the score updating for the singular IR sensor.

[![Demo: Simple I2C Communication to Update Score](https://img.youtube.com/vi/ujCYq8BOegA/0.jpg)](https://www.youtube.com/watch?v=ujCYq8BOegA)

* 5/2  
     - Using OLEDs for directions was scrapped. Addressing could not be resolved, so there were not enough pins availiable. 
     - LCD code implemented using buffer array to display scrolling messages for directions.

[![Demo: Simple I2C Communication to Update Score](https://img.youtube.com/vi/QA9UPYlx9RM/0.jpg)](https://youtube.com/watch/?v=QA9UPYlx9RM)

* 5/5  
     - Final code ready for integration completed.
     - Piezo sounds constructed and implemented in Scoreboard code with logic to be completed later. 
     - Each component of the project worked separately and was ready to implement game logic based on values from the playfield controller.
* 5/6  
     - Game logic established with results from the playfield controller. 
     - Receives the score value and identifier for the IR sensor where motion was detected via I2C.
     - After the ball passes the drain IR sensor three times, the score goes back to 0. 
     - Sound effects played for both bad and good events in the field based on the sensor 
     - Recognized that piezo delays for tone interrupted the 7-Segment display for too long, so the delay_2 function was established. 

[![Demo: Game Logic](https://img.youtube.com/vi/R-cNpH3E8zk/0.jpg)](https://youtube.com/watch/?v=R-cNpH3E8zk)

* 5/7  
     - Assembly completed. 
     - Arduino is placed on the back wall of cardboard to allow the user to view the score easily. 
     - LCD for display glued on the left-hand top side of the machine. 
* 5/9  
     - Demo Completed

# Demo
Here is a full video demo of the Pinball machine working with my implemented portion. 
[![Full Pinball Demo](https://img.youtube.com/vi/GZzr6mekYbU/0.jpg)](https://youtube.com/watch/?v=GZzr6mekYbU)

# Summary 
Overall, my design completes the intended purposes of informing the user how to play the game pre-playing. Additionally, it gives users auditory and visual cues to indicate how a player is doing. 

The thing most unique to my design is my use of functions to keep the 7-segment display updated constantly. The display cannot perform while under delays, so I created the delay_2 function in my scoreboard.ino code to make sure that the board was updated in the midst of still playing sound effects, so the user would always have access to their score.  

I also believe our the use of I2C communication provided quick and accurate results which allowed the game to run smoothly. 

# References: 
* [Implementing I2C Protocol for Arduino](https://docs.arduino.cc/learn/communication/wire/)
* [7-Segment Display Wiring & Starting Code](https://projecthub.arduino.cc/SAnwandter1/programming-4-digit-7-segment-led-display-5c4617)
* [LCD Wiring & Starting Code](https://docs.arduino.cc/learn/electronics/lcd-displays/)
* [Tones.h Constants](https://www.tutorialspoint.com/arduino/arduino_tone_library.htm)
* [Tone Arduino Library](https://www.arduino.cc/reference/en/language/functions/advanced-io/tone/)