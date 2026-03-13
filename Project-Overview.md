
# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.


# Target Build System
The build of the system will be done with **Yocto Kirkstone**

# Hardware Platform
The Hardware platform that will be used is the **Raspberry Pi 4 model B**

# Open Source Projects Used
The **ALSA Audio Driver** ( https://www.alsa-project.org/wiki/Documentation ) will be used to get the audio samples from the audio interface and then play them back after processing.


# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
Inspiration : https://github.com/cu-ecen-aeld/final-project-sota6640/wiki/Project-Overview-%E2%80%90-Audio-EQ-Driver  
Help to build yocto for Raspberry Pi : https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi   
# Source Code Organization

All the code ( Yocto and Application ) will be hosted in this github repo : https://github.com/sbaans/assignment-final-project-sbaans/tree/main

The Application code and the yocto patches (if needed) will be hosted in a **meta-aesd** layer :  https://github.com/sbaans/assignment-final-project-sbaans/tree/main/meta-aesd


# Schedule Page
The schedule page is here : https://github.com/sbaans/assignment-final-project-sbaans/wiki/Schedule-Page