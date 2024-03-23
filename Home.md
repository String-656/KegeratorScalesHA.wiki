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


## Temperature Probes

## Kegerator Controller
I used an Arduino Uni Wifi Rev2 Controller. This reports back to home assistant via 

