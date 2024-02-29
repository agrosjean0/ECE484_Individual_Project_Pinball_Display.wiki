# Proposal by: Alecea Grosjean
## Introduction / Goal 
A critical component of any game is successfully communicating what the goal of the game is or in simple terms "How can I win?". My goal is to not only provide clear communication of how the user can win the game before gameplay begins, but I also want to accurately and efficiently communicate the state of the game to the user during gameplay. By using limited textual indicators easily visible to the users and focusing more on auditory indicators I hope to create a more interactive environment that allows users to focus more on playing the game rather than on wasting effort on understanding how they are doing. 
## Component Selection
* (1) Arduino Uno
* (1) Arduino USB Connector
* (1) Directions LCD
* (1) Score 7-Segment-Display
* (2) Auditory thing 
* (1) wifi communication with playfield
* (As needed) wires 
Optional
* (As needed) Colored LEDs
* Multiplexer

Historically, pinball machines utilized DMD (dot matrix displays) to 
Options
* 7 Segment LED displays
* DMD (dot matrix displays)
* LCD character screen
* OLED (organic light emitting diode)
 
## Development Process 
#### Directions
The development process will begin with successfully printing readable directions for the game on the display. The basics of how pinball is played will be legibly printed on the screen and any additional features of our game will be explained. Based on the amount of text displayed a scrolling function might need to be implemented. 
### Communication
To update the score and indicate the state of the game to the user, communications between the Arduino controlling the displays and auditory indicators (piezo) and the Arduino reading the sensors identifying the state of the playfield needs to be established. I plan to accomplish this through ..........
#### Physical Score Indication
With communication established between the state of the playfield and controllers handling user communication/ information display, I can implement the logic to update the 7-segment score display at the appropriate times. This may include incrementing the score when the ball is hit into the hole or decrementing the score when the user loses a ball to the drain. 
#### Auditory gameplay indication
I want to prioritize the physical indication of the score since it's a critical part of the game, however, since some users might dislike taking their eyes off of the playfield during gameplay auditory indications can be utilized to indicate events to the user. I plan to utilize the sensor readings from the playfield to generate positive and negative states of the game to the user. For example, when points are scored I want the buzzer to play a victory sound effect. 
#### Mounting Devices
Put the LCD in the back of the box, but the score in the playfield, so the user never has to take their eyes off of the game
.................
#### Additional Features
If the aforementioned features are successfully implemented and additional time is left for the project plan to add more details to the LCD on the back wall of the playfield and add lights for visual appeal of the game. One thing people tend to enjoy about games is being spectated and spectating. By updating the back display with more details and adding lights, the possibility of making the game entertaining for spectators is more of a possibility. 
## Why? 
Balance of plenty of information before gameplay begins then limited useful info after the fact so that user can properly focus on game 
focus on sound indicators so that user can focus on the game rather than display
.....................