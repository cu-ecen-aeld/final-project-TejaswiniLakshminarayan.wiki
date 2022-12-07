
# Crash Detection and Notification System
# Overview

## Motivation:
There are over 5 million car accidents in the U.S. each year according to a survey conducted by National Highway Traffic Safety Administration. During these incidents, Emergency medical service response time is significant in saving the lives of the people. They are in need of accurate information about the accidents such as location and other information to provide medical services. Our project aims at identifying car crashes with the help of an onboard accelerometer sensor and providing location services using the GPS sensor to the Emergency services. This transcends the fact that the sooner the system detects a car crash, the information can be sent to the nearest response unit, which will lead to reduced response time.

## Project Goals: 

* Build a custom Buildroot image for the Beaglebone black
* Write a custom UART driver to communicate and configure the GPS sensor
* Configure the accelerometer sensor by using I2C
* Write a user space application to detect the crash(Sudden deceleration)
* Design and implement WebClient socket communication to send information(location) about the crash to servers such as Thingspeak (We will update you if we plan to use a different server)

## Stretch Goals:

* Implement custom I2C driver.
* Create SOS Alerts to the Specific Email - COMPLETED

## Block Diagram:


![AESD project block diagram](https://user-images.githubusercontent.com/95208934/200205726-84c66afd-d5e4-40d9-b98c-288a7caedb4d.png)


# Target Build System
The Target Build system is Buildroot. [Refer here](https://buildroot.org/).

# Hardware Platform
We are using a single Beaglebone black for this project. This is provided by the e-store in the ECEN department. 
Refer to details about the beaglebone here: 
[Beaglebone link](https://github.com/beagleboard/beaglebone-black)



# Open Source Projects Used
This project will be using Buildroot for building the linux kernel and image required for the beaglebone black. Links to a few resources are here:
 1. [Linux source code tree](https://github.com/torvalds/linux)
 2. [Beaglebone black buildroot setup](https://github.com/mofangju/buildroot-beaglebone)
 3. [ThingSpeak C API reference](https://github.com/phfbertoleti/ThingSpeakC)


# Previously Discussed Content

 1. Device Driver development - Lectures, Assignment (7-9), Linux Device Drivers, 3rd Edition, Jonathan Corbet, Alessandro Rubini.
 2. Socket programming - Lectures, Assignment (4-9), Linux System Programming, 2nd Edition, Robert love
 3. Building Linux kernel and image with buildroot - Lectures, Assignment 4,5,7,8

# New Content
* Buildroot build for Beaglebone black
* GPS sensor (MTK3339) and Accelerometer MPU 6050 sensors configuration.
* UART custom driver and device tree configuration.
* Build WebClient with server Thingspeak

# Shared Material
Beagle Bone Hardware Support: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support


# Source Code Organization

Buildroot Repository will be hosted at: [Tejaswini's github link](https://github.com/cu-ecen-aeld/final-project-TejaswiniLakshminarayan)

Application code for the GPS module and UART device driver will be hosted in a repository at: [Ganesh's github link](https://github.com/cu-ecen-aeld/final-project-Ganeshkm10)

Application code for the accelerometer module will be hosted in a repository at: [Pranav's github link](https://github.com/cu-ecen-aeld/final-project-prvbharadwaj1731)

ThingSpeak channel and crash data will be hosted here: [ThingSpeak Channel Link](https://thingspeak.com/channels/1969288/private_show)

# Team Project members:

* Tejaswini Lakshmi Narayan - Embedded Firmware Engineer - tela4318@colorado.edu
* Pranav Bharadwaj - Embedded Firmware Engineer - prbh1731@colorado.edu
* Ganesh KM - Embedded Firmware Engineer - gaka6506@colorado.edu

# Group Overview
* Tejaswini Lakshminarayan 
    1. Web Client-Server Socket Programming and configuration with ThingSpeak server.
    2. Buildroot configuration for beagle bone black
* Pranav Bharadwaj
    1. Accelerometer sensor data acquisition
    2. Web Client-Server Socket Programming and Integration of both GPS and Accelerometer
* Ganesh KM
    1. GPS sensor data acquisition
    2. Custom UART driver development

# Schedule Page
Refer [Schedule](https://github.com/cu-ecen-aeld/final-project-TejaswiniLakshminarayan/wiki/Schedule)
