
# Overview
The goal of the project is to be able to perform real-time **audio processing** on the **Raspberry Pi 4**

The audio hardware management is not great on the Raspberry Pi so I will use an USB audio interface to acquire and play-back the sound samples.

The **ALSA audio driver** will be added to the system and at first I will try to use the ALSA API to get the samples and the process them in a User Space apllication before play them back.

The audio processing that I would like to develop are for example the distorsion, the reverb and the delay. That development surely will used some kind of circular buffers ( new content ) to manage the audio samples. 

The final test is to be able to plug a guitar to the USB audio interface and to hear the processed sound through a speaker connected to the output of the audio interface.

![FinalProjectOverview](https://github.com/user-attachments/assets/90ac548b-39d7-4375-b9c5-be09e07a25a6)


If it is not possible to perform these processings in real time with the ALSA API, the plan will be to try to build a Real-Time Kernel and perform the processings in a kernel module

This project was mainly inspired by a previous project using BuildRoot, ALSA API and the audio component of Raspberry Pi. ( https://github.com/cu-ecen-aeld/final-project-sota6640/wiki/Project-Overview-%E2%80%90-Audio-EQ-Driver )


# Target Build System
The build of the system will be done with **Yocto Scarthgap**

# Hardware Platform
The Hardware platform that will be used is the **Raspberry Pi 4 model B**

It is supported ans there is a wiki to build Yocto for it :

Build yocto for Raspberry Pi : https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi  

An USB audio interface will be used to manage the audio input/output : the **Focusrite Scarlett** 

# Open Source Projects Used
The **ALSA Audio Driver** ( https://www.alsa-project.org/wiki/Documentation ) will be used to get the audio samples from the audio interface and then play them back after processing.

# Previous Content

The meta-aesd layer structure and the build system script ( build.sh ) 

# New Content
* Yocto build Kirkstone for Raspberry Pi 4
* Use of ALSA API
* Development of simple Audio Processing algorithms in  User Space ( use of circular buffers )

# Shared Material
Inspiration : https://github.com/cu-ecen-aeld/final-project-sota6640/wiki/Project-Overview-%E2%80%90-Audio-EQ-Driver  
Help to build yocto for Raspberry Pi : https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi   
# Source Code Organization
Only one student ( sbaans ) will work on this project.  
All the code ( Yocto and Application ) will be hosted in this github repo : https://github.com/sbaans/assignment-final-project-sbaans/tree/main

The Application code and the yocto patches (if needed) will be hosted in a **meta-aesd** layer :  https://github.com/sbaans/assignment-final-project-sbaans/tree/main/meta-aesd


# Schedule Page
The schedule page is here : https://github.com/sbaans/assignment-final-project-sbaans/wiki/Schedule-Page