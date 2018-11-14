On Monday, we continued to work on the encoders on our robotic arm. We tried to figure out why they returned random values each time that were inconsistent with the previous return values. We went into PiMIB.py and the code for the cypress chip and understood what the code was supposed to do.

On Tuesday, we changed the frequency that the raspberry pi was checking for data from the encoders, but that did not have any effect. We then started to work on the kivy for our project by adding a screen that would have numerous buttons with frequencies that create patterns on the plate. After working on this, a mentor taught us about spi and explained what it does, which really helped me understand the role of the programming aspect of spi. 

On Wednesday, we started to find and record the different resonant frequencies with the plates and took pictures so we could put them on our kivy screen of preset frequencies. Then we worked on adding plus and minus buttons next to the slider that controls the frequency to make setting the frequency more accurate. We ran into several problems with the variable storing the value of the frequency not updating, and this was due to the fact that we did not put “self” in front of the variable name. However, we were still not able to update the position of the slider once the frequency value is changed using the buttons. 

On Thursday, we finished finding all of the resonant frequencies for both the square and circle plate, and discovered how to change the position of the slider in our python code. Then we started drawing the sand patterns that these different frequencies formed in order to show the user what patterns are being formed at different frequencies.

I was absent on Friday.
