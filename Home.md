# Welcome to the ElectronicsClub wiki!

## Requirements

The main goal of this project is to drink wine with our mates. In addition to this we hope to make a hardware device that can be installed into everything from a small tinny with no battery or rain protection to a large motor cruiser with a dry cabin and 1KW of solar. Boats with 1.1KW of solar are currently out of scope.

It is the purpose of the device to protect the boat from harm. For example, by monitoring the boat's battery banks and sending an alert to the owner when the battery gets below a configured voltage you he or she can be sure that the fridge never turns off and the beer gets warm. This can also be useful to ensure that the bilge pump remain operating and the boat doesn't sink.

The device should have the ability to monitor at least three battery banks. Each monitor circuit voltage divider should have a dip switch to select between 12 or 24 volts.

In addition to measuring the voltage of up to three battery banks the system much also be able to measure continuity and current.

1. Continuity: Our primary use case for this is bilge alarms. This is a float switch that sits above the bilge. Another use case would be things like magnetic reed switches on doors for a security alarm.
2. Current monitoring: This can be used for bilge pumps to monitor how often they are coming on to monitor leaks as well as seeing if the bilge pump is failing or blocked up with debris (presumably current draw will go up with extra resistance). I can see the need to monitor ten or more circuits for current draw to better manage things like networking, refridgeration, AIS etc that are always on. Current monitoring can also be used to monitor current coming is such as from a solar array.
3. Geofencing: Boats often disappear. Sometimes through theft but mostly through dragged anchors and broken mooring lines. 

The device should monitor all of the configured voltages, currents and continuities and send them to either a server or point-to-point device. 

1. Point-to-point has the advantages of working anywhere in the world, a rare requirement admittedly.
2. A server allows multiple people to subscribe to the data stream/ alerts and can be viewed and received on any computer or personal device.

The device should communicate to the owner any information on the about three metrics to their phone as an alert.

There are many mechanism for transmitting data from the device to the server. These include:

1. WIFI
2. GSM/LTE
3. LoRa 
4. SigFox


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
