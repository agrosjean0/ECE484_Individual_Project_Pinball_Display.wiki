# Pinball Display and User Communication Proposal
#### Proposal by: Alecea Grosjean
## Introduction / Goal 
A critical component of any game is successfully communicating what the goal of the game is or in simple terms "How can I win?". My goal is to not only provide clear communication of how the user can win the game before gameplay begins, but I also want to accurately and efficiently communicate the state of the game to the user during gameplay. By using limited textual indicators easily visible to the users and focusing more on auditory indicators I hope to create a more interactive environment that allows users to focus more on playing the game rather than on wasting effort on understanding how good they are doing. 
## Component Selection
* (2) Arduino Uno
* (1) Arduino USB Connector
* (1) 128x64 Pixel OLED Display Module
![OLED Display](https://m.media-amazon.com/images/I/61EINVXbewL._AC_SX679_.jpg)
* (1) 7-Segment-Display Score Display
* (2) Piezos 
* (1) NRF24L01 Wireless Transceiver Modules
![NRF24L01 Module](https://m.media-amazon.com/images/I/51GnwOxsCnL._AC_SX679_.jpg)
* (As needed) wires 
Optional
* (As needed) Colored LEDs
* Multiplexer

Historically, pinball machines utilized DMD (dot matrix displays) to communicate details for the game such as score and rules. These displays were limited in the amount of information that could be communicated and were later replaced by LCD screens which could more easily display large amounts of information to the players. For my project, I have selected an OLED (organic light emitting diode) over the LCD and DMD displays, because of the quantity of information I need to display for the directions. For displaying the score I wanted to be a bit more classic and selected a 7-segment display. 
## Rough Draft Wiring Diagram
## Development Process 
#### Directions
The development process will begin with successfully printing readable directions for the game on the OLED display. The basics of how pinball is played will be legibly printed on the screen and any additional features of our game will be explained. Based on the amount of text displayed a scrolling function might need to be implemented. The Adafruit SSD1306 library seems like it will be sufficient to easily accomplish this on the OLED.
#### Communication
To update the score and indicate the state of the game to the user, communications between the Arduino controlling the displays and auditory indicators (piezos) and the Arduino reading the sensors identifying the state of the playfield needs to be established. I plan to accomplish this through the NRF24L01 Wireless Transceiver Modules which use SPI communication to wirelessly send and receive data between Arduinos. This will allow me to communicate with the microcontroller reading the sensors on the playfield to update my score and provide sounds based on the state of the playfield.
#### Physical Score Indication
With communication established between the state of the playfield and controllers handling user communication/information display, I can implement the logic to update the 7-segment score display at the appropriate times. This may include incrementing the score when the ball is hit into the hole or decrementing the score when the user loses a ball to the drain. 
#### Auditory gameplay indication
I want to prioritize the physical indication of the score since it's a critical part of the game, however, since some users might dislike taking their eyes off of the playfield during gameplay auditory indications can be utilized to indicate events to the user. I plan to utilize the sensor readings from the playfield to generate positive and negative states of the game for the user. For example, when points are scored I want the buzzer to play a victory sound effect. 
#### Mounting Devices
When my components are successfully communicating and updating I plan to mount the OLED to the back of the PinBox 3000 which can easily be seen by the player and spectators alike and the score will be mounted in the playfield, so that the user never has to take their eyes far off of the playfield as they are playing. Finally, I'd like to place a piezo on each of the sides of the machine so that the sound is coming from both sides of the machine instead of just one. 
#### Additional Features
If the aforementioned features are successfully implemented and additional time is left for the project plan to add more details to the LCD on the back wall of the playfield and add lights for visual appeal of the game. One thing people tend to enjoy about games is being spectated and spectating. By updating the back display with more details and adding lights, the possibility of making the game entertaining for spectators is more of a possibility. 
## Conclusion 
This design seeks to provide a balance of supplying plenty of information without overwhelming the player during gameplay so that they can focus on the game and hopefully more often succeed. If they succeed often enough to enjoy the game then they will desire to replay it and I would consider this design successful. 