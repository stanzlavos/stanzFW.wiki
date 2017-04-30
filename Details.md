# Feature details

* Some of the functionalities below can be enabled/disabled by compiler flags in "config.h".
* The folder named "data" is what gets converted into the SPIFFS image.

## SPIFFS config file (_refer utils_config.cpp/h_)

* Stored as a json file.
* File location : "**/config/config.json**".
* Please check the file to see the information currently stored.

## Blynk integration (_refer utils_blynk.cpp/h_)

* Control your HW via the Blynk app.
* Currently two functionalities added on virtual pins 0 and 1.
* Long press 0 (3 seconds) to put the board into Arduino/HTTP OTA mode (Use momentary push button in Blynk app).
* Long press 1 (3 seconds) to put the board into HTTP SPIFFS OTA mode (Use momentary push button in Blynk app).

## Arduino OTA (_refer utils_ota.cpp/h_)

* Get rid of the USB cable. The board appears as a "network port" in the Arduino IDE.
* Wireless programming from the Arduino IDE.

## Binary/SPIFFS HTTP OTA (_refer utils_ota.cpp/h_)

* Push updates to boards via the network.
* Binary as well as the SPIFFS image can be updated.
* In my deployment, I use a a Raspberry Pi to run an Apache server. A PHP script gets executed when the board checks for updates. If an update is found, image is pushed to the board.
* A binary update is pushed if the version number on the board doesn't match with the one at the server or of the MD5 of the image on the board doesn't match with the MD5 of the image in the server.
* The update script is present in the "**UpdateScript**" folder.
* **Refer Libraries section in the Wiki home page**

## Debug logs (_refer utils_debug.cpp/h_)

* Debug logs can be put to : 1) Serial console 2) Telnet 3) TFT

## Timers (_refer utils_timer.cpp/h_)

* 6 Timer are currently available.
* A framework has been added to schedule execution of user define APIs after an interval (one time or periodic).

  `bool add_timer(timer_func_t func, void *arg, uint8_t intrvl, bool repeat, uint16_t repeat_cnt);`

  * **func**        -> The function to be scheduled
  * **arg**         -> Argument to be passed to the function
  * **intrvl**      -> Schedule interval
  * **repeat**      -> Set to true if API call needs to be repeated more than once
  * **repeat_cnt**  -> The number of times the function needs to be scheduled. Default value is 0 (repeat forever)

* Refer "**utils_wifi.cpp**" for usage.

## NTP time sync (_refer utils_ntp.cpp/h_)

* Time is synced using NTP.
* Change the server as required in "**utils_ntp.cpp**".

## Framework for WiFi dependent features (_refer utils_wifi.cpp/h_)

* Use the below API to add wifi dependent functionalities : 

`bool add_wifi_dependent_func(wifi_func_t on_cncted, wifi_func_t on_discnctd, wifi_func_t wifi_handler);`

* **on_cncted**    -> gets executed when WiFi gets connected
* **on_discnctd**  -> gets executed when WiFi gets disconnected
* **wifi_handler** -> gets executed from the main loop
* This ensures that the required functionalities are setup/tore down every time WiFi is connected/disconnected.
* Refer "**stanzFW.ino**" for usage.

## Touch/TFT

* Currently, the code is written for a TFT module that uses an **ILI9341** TFT driver and **XPT2046** touch controller.
* Ideally, changes can be made to "**utils_tft.cpp/h**" and "**utils_touch.cpp/h**" to support other devices.
* **Refer Libraries section in the Wiki home page**

## The UI framework

* **This is the highlight of this firmware !!!** The intention is to provide a set of APIs that can be used to easily create touch integrated UI with multiple pages.
* All utility APIs (for UI related stuff as well as other functionalities) are in files starting with the name "**utils_**".
* All UI framework related files start with a name "**ui_**".
* All created pages (Home, Settings and future user defined pages) start with "**page_**".
* Dimension of the various entities are defined in "**ui_defs.h**".
* BMP file information can be added to "**ui_resources.h**".
* Entry point for the UI(and touch) handling is in "**utils_ui.cpp**".
    * "**setup_ui**"  -> gets called during setup. Add custom page setup API calls to this.
    * "**handle_ui**" -> is part of the framework. No user intervention code needed here.
* Not exactly memory optimized at the moment as UI elements are created once and stay for ever. This can be optimized though (at expense of some performance).

### UI_OBJ

* This is the most basic UI object class.
* Refer "**ui_obj.cpp/h**" for implementation details.
* A lot of APIs are available to add/change a lot of parameters.
* BMPs can be added to objects which in turn gets drawn when the object appears on screen.
* To save space and faster draws, only the color information from the BMPs are stored (in SPIFFS in the folder "ui").
* Compile the code in the "**BMPconvert**" folder (I run this on my Raspberry Pi) and use the binary to convert the BMPs into "***.palette**" files which can then be copied to SPIFFS and used directly.
* **If no BMP is specified, a default object is drawn.**
* Refer "**setup_statusbar**" in "**ui_statusbar.cpp**" for example creation code.

### UI_BUTTON

* An enhanced UI_OBJ object that acts as a button.
* Refer "**ui_button.cpp/h**" for implementation details.
* Can have three states : **UP**, **DOWN** and **HOLD**. Can have separate BMPs associated with each state. If no BMPs are provided, default fill colors are used to represent the object.
* Drawing the object as per the state change will be taken care by the framework. The user just needs to set "on touch" handlers to define what needs to be done when the button is pressed.
* Use the below API to set "on touch" handler. The set APIs are then called from the framework for touch events on the button.

  `bool ui_button::set_on_touch_handler(event_type, on_touch_func_t);`

   * **event_type**       -> **T_UP**, **T_DOWN **or **T_HOLD**. Preferable use UP event to trigger functionality. That is, after a DOWN is triggered, only a subsequent UP on the same object triggers the actual functionality.
   * **on_touch_func_t**  -> function to be triggered.

* Refer "**handle_flags**" API in ui_page.cpp or addition of settings button in "**page_home.cpp**" for usage.

### UI_POPUP

* Generate a POPUP message.
* Can have an OK/CANCEL button. These can be added when creating the popup.
* If OK/CANCEL buttons are not added, a time interval needs to be set which determines how long the popup is on screen.
* On touch handler needs to be added by the user if OK/CANCEL buttons are added. **User needs to call "popup_destroy"** within these handlers to ensure that the popup is destroyed.
* APIs : 

  `void popup_set(char *msg, uint8_t flags = 0);`

  * **msg**    -> Message to be displayed.
  * **flags**  -> A bitfield that determines what buttons are added. Use POPUP_OK, POPUP_CANCEL, (POPUP_OK | POPUP_CANCEL) or leave empty. If empty (no buttons are added), "timer_val" needs to be set.

  `void popup_set_on_touch_handler(uint8_t obj_mask, event_type type, on_touch_func_t f);`

  * **obj_mask**   -> The object for which touch handler is being added (OK or CANCEL).
  * **type**       -> Touch event type (T_UP, T_DOWN, T_HOLD).
  * **f**          -> Handler function.
  * Please refer "UI_BUTTON" section.

  `void popup_set_timer(uint8_t timer_val);`

  * **timer_val**  -> Period for which the popup remains on screen

  `bool popup_launch(void);`

  * After setting up the popup, launch it.

  'void popup_destroy(void);'

  * Destroy the popup. **This needs to be called explicitly from user defined OK/CANCEL button touch handler to close the popup**

### Pages

* An actual page is divided into 3 sections : 

    * Statusbar
    * User page (Toolbar + Work area)

### Statusbar (_refer ui_statusbar.cpp/h_)

* Statusbar is a standalone entity. As in, it is not exactly considered part of the user defined "page".
* "**setup_statusbar**"  -> Add user objects to the statusbar.
* "**update_statusbar**" -> Called from the UI framework.
* The statusbar can have upto 4 objects from the left of the screen indicating the status of some feature (WiFi, Blynk currently)
* Add new objects from "setup_statusbar"

  `bool ui_statusbar::add_obj(ui_obj *obj, status_func_t f=NULL);`

  * **obj** -> Object to be added. Expected object size is **16x16**.
  * **f**   -> A function that returns "bool" giving the status of the feature associated with the object.

* The name of the page is shown at the center.
* NTP synced time is shown at the right.

### Page (_refer ui_page.cpp/h_)

* Comprises of the Toolbar and the Work Area.
* Objects can be added to the toolbar. **Default toolbar objects (HOME button, BACK button)** can be added by passing appropriate flags at the time of page creation. HOME button moves control to the home page and BACK button moves control to the previous active page.
* Work area is where the user defined buttons reside.
* Work area can have up to three sub-pages. Switching between them is done by swiping on the touch screen. Arrows will be drawn on the screen if a page has multiple sub-pages.
* Work area can be of 3 types : **GRID, ROWS, FREE**.
* In **GRID** mode a sub-page can host up to **9** objects (so, total **27** objects per page). Expected object size is **48x48**. The user just needs to add objects and the objects will be drawn properly as a grid. Switching would be **left/right**.
* In **ROW** mode a sub-page can host up to **3** objects (so, total **9** objects per page). Expected object size is **128x48**. The user just needs to add objects and the objects will be drawn properly as rows. Switching would be **up/down**.
* In **FREE** mode a sub-page can host up to **9** objects (so, total **27** objects per page). It is the **users responsibility** to add objects of required dimensions and set correct co-ordinates. Switching would be **left/right**.
* Page related utility APIs can be found in "**utils_page.cpp/h**"

* Steps to add a page (_refer page_home.cpp/h or page_settings.cpp/h_): 
    * Add a new files   : "page_**<name>**.cpp/h"
    * Add a "setup API" : "setup_**<name>**_page()"
        * Use below API to create page object : 

          `ui_page *get_new_page(uint8_t id, char *name, uint8_t flags = 0);`

          * **id**    -> Page ID. Add and use from "page_id_t" enum defined in "ui_defs.h"
          * **name**  -> Page name. Will be displayed in Statusbar. Keep it short.
          * **flags** -> Add default toolbar objects.

        * Create buttons, add touch handlers and then add to work area. IDs to be used for objects should start from "**ID_USER_START**" in every page (to avoid clash with default objects such as the HOME button on the toolbar).

          `bool ui_page::add_work_area_obj(ui_obj *obj)`

        * Similarly add objects to Toolbar if required.

    * Default touch handler is provided for the page. It can be overridden : 

          `void ui_page::set_touch_handler(touch_func_t f)`

    * Call the newly created "setup" API from "**setup_ui**" API in "**utils_ui.cpp**". 
    * To launch the page, say as a result of a button press from the Home page, call the API : 
          
          `void launch_next_page(uint8_t id)`

      where "id" is the ID of the page.   