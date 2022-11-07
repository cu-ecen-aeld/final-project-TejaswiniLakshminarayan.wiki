

# Overview

## Motivation:
There are over 5 million car accidents in the U.S. each year according to the survey conducted by National Highway Traffic Safety Administration. During these incidents, Emergency medical service response time is significant in saving lives of the people. They are in need of accurate information of the accidents such as location and other information to provide medical services. Our project aims at identyfing car crashes with the help of onboard accelerometer sensor and providing location services using the GPS sensor to the Emergency medical unit. This transcends to the fact that as soon as system detects the car crash. Information can be sent to the nearest response unit. This will eventually reduces the response time.

## project Goals: 

* Build a custom Buildroot image for the Beaglebone black.
* Write a custom UART driver and configure GPS sensor.
* Configure accelerometer sensor and write an application to detect the crash (Sudden deceleration)
* Design and Implememnt webclient socket communication to send information about the crash to the servers such as Thingspeak.We will update if we plan to use    different server.

## Stretch Goals:

* Implement I2C driver.
* Create SOS Alerts to the emergency contact number.

## Block Diagram:




# Target Build System
Target Build system is Buildroot.refer here

# Hardware Platform
We are using a single Beaglebone black for this project. This is provided by the e-store in the ECEN department. 
Refer details about the beaglebone here: 



# Open Source Projects Used
This project will be using Buildroot for building the linux kernel and image required for the beaglebone black.


# Previously Discussed Content

 1. Device Driver development - Lectures, Assignment (7-9), Linux Device Drivers, 3rd Edition, Jonathan Corbet, Alessandro Rubini.
 2. Socket programming - Lectures, Assignment (4-9), Linux System Programming, 2nd Edition, Robert love
 3. Building linux kernel and image with buildroot - Lectures, Assignment 5,7, 8

# New Content
* Buildroot build for Beaglebone black
* GPS sensor (MTK3339) and Accelerometer MPU 6050 sensors configuration.
* UART custom driver and device tree configuration.
* Build Webclient with server Thingspeak

# Shared Material
 Will be updated

# Source Code Organization

Buildroot Repository will be hosted at: 

Application code for GPS module will be hosted in in a repository at 

Application code for accelerometer module will be hosted in in a repository at 

# Team Project members:

* Tejaswini lakshminarayan - Embedded Firmware Engineer - 
* Pranav - Embedded Firmware Engineer - 
* Ganesh KM - Embedded Firmware Engineer - gaka6506@colorado.edu

# Group Overview

# Schedule Page
TBD: Include link to shared schedule wiki page below.

