# Overview

This page provide's an overview of Armando's contribution to the AESD Final Project LAN Lights

# Video Outline
[![AESD Final Project Video](https://img.youtube.com/vi/0bD6wCi9O5U/0.jpg)](https://www.youtube.com/watch?v=0bD6wCi9O5U "AESD Final Project Video")

The video demonstrates:
* Downloading Project Source
* Building Project Using **build-bbb.sh**
* Setting up and flashing uSD card with Linux Image using **flashsd.sh**
* Setting up Beaglebone Black, LED, Ethernet, uSD card, and Power
* Demonstrate client connecting to server on Beaglebone Black (**runclient.sh**)
* Demonstrate sending LED state commands and starting/stopping light pattern, changing light pattern speed.

## Challenges
My most difficult challenge when implementing this project were:
* Configuring recipes in Yocto.
* Reading the Yocto documentation. 
* Understanding how rootfs overlays work in Yocto

## Lessons Learned
The most important topics I learned from this project were:
* Reading the Yocto documentation.
* Learning to read through forums and mailing lists for solutions.
* Basic LAN networking concepts between devices.
* Utilizing GPIO device drivers on Beaglebone Black
* Using pthreads to accomplish listening and sending tasks in parallel. 
