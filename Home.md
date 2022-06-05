# Welcome to the ElectronicsClub wiki!

## Features

The base features for the YachtBox device are:

1. Voltage: Ability to measure voltages for battery monitoring. There should be three voltage dividers to support this. Each voltage divider has a dip switch to select between 12 or 24 volts.

2. Continuity: Our primary use case for this is bilge alarms. This is a float switch that sits above the bilge. Another use case would be things like magnetic reed switches on doors for a security alarm.

3. Current monitoring: This can be used for bilge pumps to monitor how often they are coming on to monitor leaks as well as seeing if the bilge pump is failing or blocked up with debris (presumably current draw will go up with extra resistance). I can see the need to monitor ten or more circuits for current draw to better manage things like networking, refridgeration, AIS etc that are always on. Current monitoring can also be used to monitor current coming is such as from a solar array.

## Victron Connect 

https://pysselilivet.blogspot.com/2021/02/victron-vedirect-with-raspberry.html

## Software

Signal K - https://signalk.org/ Signal K is a standard for data sharing in a marine environment. It provides a gateway between NMEA data and a PC.

Signal K and ESP32 - https://github.com/SignalK/SensESP
 
Home Assistant - https://www.home-assistant.io/docs/ Home Assistant provides an interface to bring together all the IoT devices and add dashboards and notifications among other things.

ESPHome - https://esphome.io/ Used to configure and flash ESP32 boards

ESPHome-flasher - https://github.com/esphome/esphome-flasher
For some reason ESPHome fails to flash a card with a new image the first time. This utility can be used to write the .bin file directly to the ESP32.

node-red - https://www.youtube.com/watch?v=GeN7g4bdHiM

MQTT - https://docs.arduino.cc/tutorials/uno-wifi-rev2/uno-wifi-r2-mqtt-device-to-device

Arduino IDE - https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

## Hardware

ESP32 with marine power and NMEA connectivity. https://hatlabs.fi/product/sailor-hat-with-esp32/?v=6cc98ba2045f

4G Modem: https://www.mwave.com.au/product/teltonika-rut240-industrial-4g-lte-wireless-router-with-wifi-ac21176

RF Comms: https://jfrog.com/connect/post/nrf24-vs-lora-for-wireless-communication-between-iot-devices/

## Resources

Using the Arduino IDE with ESP32 boards - https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

Measuring voltage with an Arduino and a voltage divider - https://startingelectronics.org/articles/arduino/measuring-voltage-with-arduino/
