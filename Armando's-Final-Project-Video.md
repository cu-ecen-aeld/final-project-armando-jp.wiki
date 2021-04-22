# Overview

This page provide's an overview of Armando's contribution to the AESD Final Project LAN Lights

# Video Outline
See <TODO: insert link to video>

The video demonstrates:
* Downloading Project Source
* Building Project Using Scrip
* Setting up and flashing uSD card with Linux Image
* Setting up Beaglebone Black, LED, Ethernet, uSD card, and Power
* Building client application
* Demonstrate client connecting to server on Beaglebone Black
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
