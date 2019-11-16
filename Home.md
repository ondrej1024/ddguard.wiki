Welcome to the DD-Guard Wiki!

This space is dedicated to the coordination of the project activities. It should help anyone who wants to contribute getting started quickly.

# Project Status

DD-Guard is currently a prototype which works fine for me and my family. Some effort is needed to make it available for non technically skilled people who just want to use this system to monitor the diabetes data of a person they care for.

# Things to do

## The Gateway
### Hardware
The gateway device I am currently using is an [RPi3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) which is powered from a wall plug power supply, which means it is not mobile. The next step is running the gateway on the smaller [RPi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/) and trying to power it from a power bank (or similar). This way the gateway can be carried along in the backpack by the T1D. The problem to solve when moving around is the Internet connection to the Cloud service which could be provided by the Wifi of a mobile phone in hot spot mode.

### Software
The gateway runs a Python application which reads the sensor and pump data from the 670G and forwards it to the [Blynk](https://blynk.io/) cloud service. This is a very easy way to get the data to display on a Smartphone app. Having this working at the moment, more system integrations are planned.

I have already started working on the [Nightscout](http://www.nightscout.info) uploader option so people who want to view the data via their personal Nightscout cloud server will be able to do so.

I am also looking into an uploader option to [Tidepool](https://www.tidepool.org) which is an excellent cloud service for diabetes data management.

Also the [Pushover](https://pushover.net/) service could be integrated quite easily. This would allow to send notifications of critical events to the smartphone.

All these services need some configuration (e.g access tokens and web URL). This is currently done with an ini style configuration file which is edited manually on the gateway. To make this more user friendly a nice and intuitive configuration web interface is needed. 

In order to make this web interface accessible we also need a way to connect to the gateway easily from the smartphone or PC. There are a few ways to do this. The solution I prefer is running the gateway in Wifi access point mode initially until the configuration is complete, so the user can reach the gateway connecting to the Wifi network it provides. The initial configuration will include the credential for the local Wifi so the gateway can connect to it as  client device subsequently.

## The Cloud service

## The Smartphone app