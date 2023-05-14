> TODO: Write about the __Technical Stack__ and the __Tools__ used for the project. Furthemore, reason about the choice of the tools.

# Technical Stack and Tools

This wiki page serves as an overview of the technical stack and tools used for the project and also elaborates on why these choices were made.

## Table of contents

- [Technical Stack and Tools](#technical-stack-and-tools)
  - [Table of contents](#table-of-contents)
  - [Wio Terminal](#wio-terminal)
    - [C++](#c)
    - [Arduino IDE](#arduino-ide)
  - [Terminarium web app](#terminarium-web-app)
    - [JavaScript](#javascript)
    - [Vue.js](#vuejs)
    - [Chart.js](#chartjs)
    - [Firebase realtime database](#firebase-realtime-database)
  - [Other tools](#other-tools)
    - [Mosquitto](#mosquitto)

## Wio Terminal

### `C++`

- Exclusively used in the `Wio Terminal`.
- `C++` is used in the development of functionalities for the `Wio terminal` because of the abundance of  documentation, learning resources and libraries available, as well as it being supported by `Arduino IDE`.

### `Arduino IDE`

- Used for working with the wio terminal.
- `Arduino IDE` is used mainly because of its many essential features for working with microcontrollers such as the `Wio Terminal` being supported by default. The official documentation for getting started with the Wio Terminal also uses `Arduino IDE`.

- TODO: Expand on this section

## Terminarium web app

### `JavaScript`

- This project uses `JavaScript` in both the __front-end__ and the __back-end__.
  - TODO: Expand on why.

### `Vue.js`

- The front-end of the web application is developed using `Vue.js`
  - TODO: Expand on why this specific framework was chosen over other frontend alternatives.

### `Chart.js`

- `Chart.js` is a `JavaScript` library used in the Terminarium web app for generating graphs for the purpose of displaying sensor readings.
- This framework is deemed to be suitable for our purposes because of it being easy to integrate with the web application as well as having all necessary features, and because of how widely used and well documented it is.

### `Firebase realtime database`

- `Firebase realtime database` is being used for storing sensor readings from the `Wio terminal`.
- TODO: Expand on why this specific database solution was chosen over other alternatives.

## Other tools

### `Mosquitto`

- We use the `MQTT` messaging protocol for sending and receiving data from/to the `Wio Terminal`
  - TODO: Expand on why this specific messaging protocol was chosen above possible alternatives.
