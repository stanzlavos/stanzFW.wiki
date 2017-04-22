# Feature details

* Many of the functionalities below can be enabled/disabled by compiler flags in "config.h"

## SPIFFS config file (_refer utils_config.cpp/h_)

* Stored as json file
* File location : "/data/config/config.json"
* Please check the file to see the information currently stored

## Blynk integration (refer utils_blynk.cpp/h)

* Control your HW via the Blynk app
* Currently two functionalities added on virtual pins 0 and 1
* Long press 0 (3 seconds) to put the board into Arduino/HTTP OTA mode (Use momentary push button in Blynk app)
* Long press 1 (3 seconds) to put the board into HTTP SPIFFS OTA mode (Use momentary push button in Blynk app)

## Arduino OTA (refer utils_ota.cpp/h)

* Get rid of the USB cable. The board appears as a "network port" in the Arduino IDE
* Wireless programming from the Arduino IDE

## 