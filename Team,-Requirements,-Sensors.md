## Sure, but what does this do?

The project is an __all-in-one integrated__ system for monitoring the environment of terrariums and other kinds of bioactive enclosures. Through the use of sensors contained in the enclosure and connected to a terminal, environmental measurements are conveyed to a __web-based user interface__ which communicates both raw and processed data and analytics. This will enable users to stay informed about the conditions of their terrarium remotely.

Furthermore, the system will _notify_ the user in the event of an __emergency__ where environmental conditions fall outside of desired limits. These can either be user-defined or based on a specific preset. The system is designed to be easily expandable and customizable to fit the needs of the user.

## Requirements and Specifications

### (Initial) List of Sensors

The team has considered the following sensors (as per the initial scope of the project):

1. __Grove - Light Sensor v1.2__ ([link](https://wiki.seeedstudio.com/Grove-Light_Sensor/)),
2. __Grove - Loudness Sensor__ ([link](https://wiki.seeedstudio.com/Grove-Loudness_Sensor)),
3. __Grove - Multi Color Flash LED__ (5mm) [link](https://www.seeedstudio.com/Grove-Multi-Color-Flash-LED-5mm.html),
4. __Grove - Temperature & Humidity Sensor__ ([link](https://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor)),
5. __Grove - Moisture Sensor__ ([link](https://wiki.seeedstudio.com/Grove-Moisture_Sensor)),
6. __Grove - Vibration Sensor__ (SW-420) [link](https://wiki.seeedstudio.com/Grove-Vibration_Sensor_SW-420/);
   - __Breadboard/Hub Grove__ (for the connection between the above-mentioned sensors; similar to [link](https://wiki.seeedstudio.com/Grove-I2C_Hub/)).

### (Initial) List of Requirements

1. The system shall be able to measure the __light intensity__ in the enclosure.
2. The system shall be able to measure the __loudness / sound intensity__ in the enclosure.
3. The system shall be able to measure the __temperature__ in the enclosure.
   1. The system shall be able to support __different temperature scales__ (Celsius, Fahrenheit, Kelvin).
4. The system shall be able to measure the __humidity__ in the enclosure.
5. The system shall be capable of detecting levels of __vibrations__ in the enclosure.
6. The system shall be able to detect the __moisture__ levels within the enclosure.
7. The system shall be able to detect whether all the parameters obtained from the sensors are within the __desired ranges__.

#### User Stories

1. As a user, I want to be able use software to monitor the environmental conditions of my terrarium, such that I can stay informed about these conditions when I am busy and not present in the same physical space.
2. As a user, I want to be able to set the desired ranges for the environmental conditions, such that the system can notify me in the event of an emergency.
3. As a user, I want to be able to understand the interface intuitively, such that I can use the system without any prior knowledge and without the need for extensive documentation.
4. As a user, I want to see analytics on the measurements recorded in my terrarium, such that I can observe long-term patters, see the bigger picture and ultimately make more informed decisions.
   
## Refined List of Requirements

### Sprint #1

A more _refined_ list of requirements as part of the goals for __Sprint #1__ which it is represented by the following __milestone__ ([link](https://git.chalmers.se/courses/dit113/2023/group-15/terminarium/-/milestones/1)) can be obtained within the milestone's definition. Some highlighted requirement specifications (in the form of user stories) are:
1. As a user, I want the temperature and humidity levels displayed in the Wio Teminal, so that I can check the current status of the enclosure. 
2. As a user, I want to access to light intensity data, so that I can monitor my terrarium. 
3. As a user, I want access to moisture data from my terrarium presented in a readable format, so that I can monitor the moisture levels. 

### Sprint #2

\<TBA\>

