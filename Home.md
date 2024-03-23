# Kegerator Scales - Using Home Assistant

This project is to build keg scales, read temperatures and report these signals back to Home Assistant. Each section details parts and the code I wrote to report back to Home Assistant. This repo includes the home assistant configuration as well. Note that this is highly customised for use with Home Assistant. The Kegerator controller is a "mail box", performing little functionality. In this case I've used a spare Arduino controller I had no purpose for, cheaper ESP chips could be used.

Each part of the architecture diagram below is described in detail with a description, parts, communication and code. Any external tutorials also linked. 

## Architecture Layout
![Arch2](https://github.com/String-656/KegeratorScalesHA/assets/22923621/62c88823-5884-49a6-9064-7a241a25767a)


## HX711 Scales
This is using a 3d Printed model from FloppyKnockers on Thingverse. I used a CR-10 to print the scales, however any 3d printer can be uses as long as it is large enough to print the model. 
[3d Printer Model](https://www.thingiverse.com/thing:6007574)

### Parts
[Amazon AU - Scales](https://www.amazon.com.au/gp/product/B0BRWKQQJK/ref=ox_sc_act_title_1?smid=A2T6KF2G5MBJQ9&psc=1)

Wiring
This video is another way of creating something similar, however it's only the keg scales and using different chips. 
[DIY Scales](https://youtu.be/QF1B8yD9jy4?t=497)

I used USB cables and built a break out board for the 5 USBs 

[USB cable](https://www.amazon.com.au/Astrotek-USB-2-0-Transparent-cable/dp/B00J8LVS6C/ref=sr_1_16?crid=3JVPUPEZHPO3V&keywords=usb+a+cable+type+A+to+type+A&qid=1707481261&sprefix=usb+a+cable+type+a+to+type%2Caps%2C341&sr=8-16})

[USB Sockets](https://www.amazon.com.au/Female-Socket-Breakout-Computer-Breadboard/dp/B0CJ8HZGGS/ref=sr_1_4?keywords=usb+breakout+board&qid=1707481090&sr=8-4-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)


## Temperature Probes
These connect back to the Arduino, then sent via MQTT. How to guide on how to wire up.
[How to guide](https://lastminuteengineers.com/ds18b20-arduino-tutorial/)

### Parts
[Temp Probes](https://www.amazon.com.au/GoldenTrading-DS18B20-Temperature-Thermometer-Waterproof/dp/B01FH62A72)

## Kegerator Controller
I used an Arduino Uni Wifi Rev2 Controller. This reports back to home assistant via MQTT
### 
[Ardunio](https://store.arduino.cc/products/arduino-uno-wifi-rev2)
