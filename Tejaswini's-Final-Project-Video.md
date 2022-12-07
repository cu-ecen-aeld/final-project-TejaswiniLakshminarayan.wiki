# Overview

This page provides an overview of [Tejaswini Lakshminarayan](https://github.com/TejaswiniLakshminarayan)'s contribution to the AESD Final Project Crash Detection and Notification system

# Video Outline
[Project Demo]()

The video demonstrates:
* Overview of the project
* My Contributions
   * Beaglebone Black Hardware bring-up with Buildroot
   * Enabling SSH access with static IP
   * Applying UART patch to enable UART1, UART4 and UART5 for custom driver implementation
   * Scripts to compile the user space accelerometer and GPS programs and install the executable on Beaglebone Black
   * Scripts to load and unload UART driver module
   * Enabling internet access on Beaglebone to communicate with _ThingSpeak_ over socket
   * Socket programming to send the crash data to _ThingSpeak_ and notification system
* Complete Project Demo

## Challenges
The challenging tasks when implementing this project were:
* The custom UART patch was not compatible with the latest buildroot version. It required me to migrate to the older buildroot version
* Integrating each of the user space program to compile and execute on beagle bone required me to learn about compiler flags
* Socket programming to send the data to _ThingSpeak_ Cloud server using C. I was facing issues while connecting to the ThingSpeak IP 184.106.153. This issue was resolved by making the router as the gateway. 

## Lessons Learned
The most important topics I learned from this project were:
* Beaglebone Black hardware bringup, setting up cross-compiler, SSH access, scripts to bring in user space code to kernel image, scripts to load driver 
  modules, establishing connection with cloud and sending data to cloud using RESTful API
* The `-static` option during compiling links a program statically, it does not require a dependency on dynamic libraries at runtime in order to run
* The `-lm` option during compiling is required when using `math.h`. This is because `math.h` has implementations in libm.so as opposed to `stdio.h` and `stdlib.h` having implementation in `libc.so`. The split in `libc.so` and `libm.so` requires this additional flag



