> TODO: write about the documentation of the codebase of the proejct. List the structure of the project with the explanations of the sub-folders, files, components, libraries, etc. Provide a justification for the choice of the structure.

# Codebase Documentation

This subpage of the wiki acts as a centralized page which documents the codebase in its entirity, in order to give contributors and other interested parties an accessible overview of the codebase.

## Table of Contents

- [Codebase Documentation](#codebase-documentation)
  - [Table of Contents](#table-of-contents)
  - [Wio Terminal](#wio-terminal)
    - [mqtt.h](#mqtth)
    - [pins.h](#pinsh)
    - [screen\_control.h](#screen_controlh)
    - [screen\_draw.h](#screen_drawh)
    - [utils.h](#utilsh)
  - [Terminarium Web Application](#terminarium-web-application)
    - [Front End](#front-end)
      - [Components](#components)
        - [AccessButton.vue](#accessbuttonvue)
        - [Avatar.vue](#avatarvue)
        - [Background.vue](#backgroundvue)
        - [Chart.vue](#chartvue)
        - [DefaultPageLayout.vue](#defaultpagelayoutvue)
        - [Footer.vue](#footervue)
        - [Header.vue](#headervue)
        - [Homepage.vue](#homepagevue)
        - [SelectTerrariumPage.vue](#selectterrariumpagevue)
        - [SetSensorRanges.vue](#setsensorrangesvue)
        - [UserSettings.vue](#usersettingsvue)
      - [Modules](#modules)
        - [averageValues.js](#averagevaluesjs)
        - [chartGenerator.js](#chartgeneratorjs)
        - [config.js](#configjs)
        - [fetch.js](#fetchjs)
        - [utils.js](#utilsjs)
    - [Back End](#back-end)
      - [Modules](#modules-1)
        - [dataHandler.js](#datahandlerjs)
        - [database.js](#databasejs)
        - [mqtt.js](#mqttjs)
        - [utils.js](#utilsjs-1)

## Wio Terminal

This section documents the **Wio Terminal** codebase. Note that all `.cpp` source files have a corresponding `.h` header file.

### Terminarium.ino

Contains the main program sketch for the **Wio Terminal**. It imports the code from all of the below files, initializes the peripherals (sensors, LCD screen and navigational buttons) and executes the main program loop.

The program loop is further divided into sections:
* **READING**: contains functions for reading the current sensor values and storing them in variables.

* **PARSING**: contains functions to parse the stored raw data into humanly comprehensible values. For the **temperature & humidity** sensor this involves parsing into Celcius and % Relative Humidity readings. For the **vibration** sensor it involves parsing into an affirmative or negative `String` reading. For the rest of the sensors, the data is mapped to a % out of 100.

* **PRINTING**: prints the parsed sensor values to the serial monitor.

* **PUBLISHING**: publishes the sensor values via the `MQTT` broker using the appropriate topic names (defined via macros, unique to each sensor reading type).

* **DRAWING**: calls the general function to draw directly on the **Wio Terminal's** LCD screen, which itself branches out into modular subfunctions contained in `screen_draw.cpp`.

* **CONNECTING**: calls the functions to connect to `WiFi` and `MQTT` broker, as well as to maintain this connection by listening. 

An important aspect of the program loop is the loop interval. This interval is defined via macro in terms of milliseconds and determines the rate at which certain functions are called. Generally, **Printing** and **Parsing** will occur on every single program loop iteration, while all the rest of the functions will occur once per defined interval. This ensures that the sensors are very responsively gathering readings, but the rest of the program is running at a more humanly perceivable pace.

### mqtt.cpp

Contains variables storing network information necessary for establishing `MQTT` connection, primarily `SSID`, `WiFi Password`, `SERVER` (broker address), as well as topic names for publishing and subscribing.

Also contains functions necessary for connectivity, including a function for connecting to `WiFi` network, connecting to `MQTT` broker, and a callback function that runs every time a message is received (specifically for saving incoming new sensor ranges).

Other functions called throughout the program, like the listening function to maintain `MQTT` connection, are imported from the [rpcWifi](https://github.com/Seeed-Studio/Seeed_Arduino_rpcWiFi) and [PubSubClient](https://pubsubclient.knolleary.net/) external libraries.

### pins.h

Contains a list of macros denoting the pins for each sensor attached to the **Wio Terminal**, which are reused for readability throughout the main program .ino file.

### screen_control.cpp

Defines the possible screen states by declaring representative corresponding enums. These are used throughout the program, and particularly by  `screen_draw.cpp`, to identify or modify the current screen and conditionally trigger events specific to screen context.

Also controls the transfer from screen to screen by containing the functions executed upon physical button press, equal in number to the number of buttons in the **Wio Terminal** thumbstick (`RIGHT`, `LEFT`, `UP`, `DOWN`, `MID`). These functions contain switch cases that determine the event triggered by button press depending on the current screen state. For example, if current screen is a sensor screen, pressing the `DOWN` button will transfer to dashboard screen; however if current screen is the user input screen, the `DOWN` button will just move the highlight cursor down the onscreen keyboard.

### screen_draw.h

TODO: Document the contents of this file

### utils.h

TODO: Document the contents of this file

## Terminarium Web Application

This section documents the **Terminarium Web Application** codebase

### Front End

This section documents the code developed for the front-end

#### Components

This section docuements the `Vue` components

##### AccessButton.vue

TODO: Document the contents of this file

##### Avatar.vue

TODO: Document the contents of this file

##### Background.vue

TODO: Document the contents of this file

##### Chart.vue

TODO: Document the contents of this file

##### DefaultPageLayout.vue

TODO: Document the contents of this file

##### Footer.vue

TODO: Document the contents of this file

##### Header.vue

TODO: Document the contents of this file

##### Homepage.vue

TODO: Document the contents of this file

##### SelectTerrariumPage.vue

TODO: Document the contents of this file

##### SetSensorRanges.vue

TODO: Document the contents of this file

##### UserSettings.vue

TODO: Document the contents of this file

#### Modules

This section documents the modules that are part of `terminarium-web`

##### averageValues.js

`averageValues.js` has the single purpose of calculating the average values for all sensors given a specific time range.
This is accomplished in the `averageSensorValues(hours)` function. The hours parameter defines how far back in hours from the current time data will be fetched.
The function returns a *promise* which resolves to a map containing all sensor values with the following structure: `Key: Sensor name, Value: Average sensor reading`. This method is *reliant* on the readSensorRange() for getting the actual sensor values from the database. The average value in itself is calculated by summing all the values and dividing by the number of entries.

##### chartGenerator.js

TODO: Document the contents of this file

##### config.js

TODO: Document the contents of this file

##### fetch.js

TODO: Document the contents of this file

##### utils.js

TODO: Document the contents of this file

### Back End

This section documents the code developed for use in the back-end

#### Modules

TODO: Document the contents of this file

##### dataHandler.js

TODO: Document the contents of this file

##### database.js

TODO: Document the contents of this file

##### mqtt.js

TODO: Document the contents of this file

##### utils.js

TODO: Document the contents of this file
