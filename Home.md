* I will be working on this project as and when I get time. :) There are definitely many more activities planned.
* I will try to add a video showing the capabilities at the earliest.
* I am not sure how fast I will be able to respond to issues, but I definitely will.
* You can always support me by making contributions : [Support Me !!!](https://www.paypal.me/stanzlavos)

# Activities planned     

* Text boxes
* On-screen keyboard
* Settings pages for existing stuff (WiFi, Blynk etc)
* Adafruit IO integration
* Fauxmo integration
* A programmable IR remote 
* ...

# Feature list

* SPIFFS Config file (for storing WiFi credentials, Blynk auth etc)
* Blynk integration
* Arduino OTA (using Arduino IDE)
* Binary/SPIFFS HTTP OTA
* Debug logs via Telnet
* Timers
* NTP time sync
* Framework for WiFi dependent features
* Touch integration
* TFT integration
* UI/Touch as a framework so that new pages can be created easily

# Libraries

* **ESP8266 HTTP_UPDATE** library **needs some patches**. Please check the "**Patches**" folder for the same.
* **Adafruit GFX/ILI9341** libraries are supported. **A patch from the "Patches" folder needs to be taken if using these libraries** (a pull request has been raised for the same. Not yet integrated).
* **TFT_eSPI** TFT library is currently used as it is faster.
* **XPT2046_Touchscreen** 
* **ArduinoJson**
* **Blynk**
* **RingBufCPP**
* **NTPtimeESP** -> I had modified this library. This change has been integrated into the main repo.

# UI Resource

Most of the images used are taken from findicons.com. I had downloaded a lot if icons. Below are a few people/group whose work was useful (I hope I have not missed out anyone) : 

Kara & Andrew McCarthy
Bill Lee
Asher
Chris Cronje
Jack Cai
designdeck.co.uk
komfort-zone 

# Connections for ILI8341/XPT2046

ILI9341 &emsp;&emsp;ESP8266 &emsp;&emsp; XPT2046
=======================================================

<p>SDD/MISO-----------------D6-----------------------------T_DO</p>
<p>LED------------------------3.3V</p>
<p>SCK------------------------D5-----------------------------T_CLK</p>
<p>SDI/MOSI-----------------D7------------------------------T_DIN</p>
<p>DC/RS---------------------D1</p>
<p>RESET---------------------3.3V</p>
<p>CS-------------------------D2</p>				
<p>GND-----------------------GND</p>
<p>VCC------------------------3.3V</p>
<p>----------------------------D8------------------------------T_CS</p>

![](https://github.com/stanzlavos/stanzFW/blob/master/Connections/Connection.jpg)