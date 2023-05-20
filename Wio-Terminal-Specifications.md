> TODO: write about significant aspects (in terms of both hardware and software) relevant to the __Wio Terminal__.

The **Wio Terminal** developed by **Seeed Studioi** is a microcontroller powered by a **ATSAMD51P19** microchip (SAMD-51 series) with a core running at **120MHZ**. In addition

### Memory
The **Wio Terminal's** main chip has a **Program Memory** size of **512KB**, of which the program sketch occupies roughly **202KB** (39%).

It has a **RAM** size of 192KB. This specification caused some difficulties during development due to the higher memory demanded by using some of the more resource-intensive libraries in conjunction like [rpcWifi](https://github.com/Seeed-Studio/Seeed_Arduino_rpcWiFi) and the sprite drawing functions of [TFT_esPI](https://github.com/Bodmer/TFT_eSPI) in conjunction. These difficulties are outlined in the [Sprint #2 Challenges](https://git.chalmers.se/courses/dit113/2023/group-15/terminarium/-/wikis/Sprint-2-Challenges).

It also has a **Flash Memory** size of **4MB**, which the program can optionally use to store data that would ordinarily not persist after powering the **Wio Terminal** off and on again. This functionality is achieved by using the external [FlashStorage_SAMD](https://github.com/khoih-prog/FlashStorage_SAMD) library, which enables writing to `SAMD51` boards' flash storage using emulated-EEPROM.] 

**NOTE:** flash memory has a limited amount of write cycles (estimated at around 10,000 writes) before "wearing out" and beginning to lose the ability to retain data. However, the **Terminarium** program sketch only writes when the user inputs their own custom network information from the **Wio Terminal** itself, so expending the available write cycles occurs at a negligible rate. Users can opt out of flash storage saving functionality by modifying the program sketch, either by commenting out line `212` of `user_input.cpp` or by manually changing network info under `mqtt.cpp` when desired.

### Display
The **Wio Terminal** has a **2.4 inch**, `320 x 240` LCD display with a backlight. The display is made use of by the **Terminarium** program user interface. The program draws directly to the screen RAM using functions from the [TFT_esPI](https://github.com/Bodmer/TFT_eSPI) library. It does not make use of the library's sprite and screen buffer features due to the technical memory limitations of the hardware (*see* [Sprint #2 Challenges](https://git.chalmers.se/courses/dit113/2023/group-15/terminarium/-/wikis/Sprint-2-Challenges)). 
 


