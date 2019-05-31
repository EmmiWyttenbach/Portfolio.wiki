Final Portfolio Entry: a Summary of my Senior Year

This past year in engineering, I worked on programming the Chladni Plates project. When I was first assigned to the project, I had no experience with programming hardware components. I spent the first part of the year familiarizing myself with the different circuit boards and understanding how they functioned. The project I was assigned to had numerous software and hardware issues, and we spent most of our time troubleshooting using a logic analyzer and a cypress chip debugger. Through repeated troubleshooting, I have become quite confident and experienced in evaluating problems in our project by isolating either the hardware or software. Working on this project for so long has taught me patience and perseverance as components such as our encoders, frequency generators, and stepper motors began malfunctioning a few weeks after we fixed it. 

[[images/IMG_1274.JPG]]
This is a picture of the robotic arm on our project.

Specifically, we spent our time working on improving the functionality of our robotic arm. Three of the motors have encoders on them, and we spent a long time debugging the cypress chip, which receives the encoder readings and sends it to the raspberry pi. Another improvement we were working on was being able to send encoder values to the cypress chip and getting the chip to act as a limit switch by setting a GPIO pin to low when that encoder value is reached. This improvement would make the the arm move much more quickly and efficiently, since there would no longer be a need for the raspberry pi to continuously check the encoder values and relay this information to the Slush board. While I had some participation in writing the cypress chip code, I was mostly involved in testing new versions of the code and figuring out its bugs. Another aspect of our project that we worked on was getting our stepper motors to work properly. Several times, the arm motors would simply stop working, and we were not able to figure out what was wrong since it would begin working again a few days later. Finally, near the end of the year, we learned that the reason the motors would stop working was because they would overheat and then stop moving. We spent a while configuring the motors with numerous specific settings and after this, they worked much more reliably and smoothly. We also improved the user interface for our project by adding another screen with buttons that set the different plates to certain resonant frequencies. This allowed for users to be able to have a better understanding of what this project was supposed to do, since the user interface before was rather confusing and unclear as to what the project was supposed to do. 

[[images/IMG_1299.JPG]]
This is a picture of the motor we put in place of the first motor controlling the robotic arm on our project.

[[images/IMG_1340.JPG]]
This is an image of the multi-interface board on our project. The blue circuit board is the cypress chip.

[[images/IMG_1383.JPG]]
This is a picture of the setup that we were using to test the motors.


In conclusion, after reflecting on my senior year in the DPEA, I realized that the most valuable part of my experience was learning how to problem solve and persevere. By learning to ask for help and using the Internet as a guide, I was able to understand the components that I was working with and figure out problems on my own. 
