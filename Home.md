# Kegerator Scales - Using Home Assistant

This project is to read the weight of a kegs and temperate of the kegerator. It details parts and the code I wrote to report back to Home Assistant. This repo includes the home assistant configuration as well. Note that this is highly customised for use with Home Assistant. The Kegerator controller is a "mail box", performing little functionality. In this case I've used a spare Arduino controller I had no purpose for, cheaper ESP chips could be used.

This Wiki will detail a description, parts, communication for each component detailed below.  

## Architecture Layout
![Arch2](https://github.com/String-656/KegeratorScalesHA/assets/22923621/62c88823-5884-49a6-9064-7a241a25767a)


## Kegerator Controller
I used an Arduino Uni Wifi Rev2 Controller. This reports back to home assistant via 