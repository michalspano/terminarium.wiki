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

This section documents the **Wio Terminal** codebase

### mqtt.h

TODO: Document the contents of this file

### pins.h

TODO: Document the contents of this file

### screen_control.h

TODO: Document the contents of this file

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
