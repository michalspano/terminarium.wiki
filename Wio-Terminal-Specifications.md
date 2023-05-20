> TODO: write about significant aspects (in terms of both hardware and software) relevant to the __Wio Terminal__.

The **Wio Terminal** developed by **Seeed Studioi** is a microcontroller powered by a **ATSAMD51P19** microchip (SAMD-51 series) with a core running at **120MHZ**. In addition

### Memory
The **Wio Terminal's** main chip has a **Program Memory** size of **512KB**, of which the program sketch occupies roughly **202KB** (39%).

It has a **RAM** size of 192KB. This specification caused some difficulties during development due to the higher memory demanded by using some of the more resource-intensive libraries in conjunction like [rpcWifi](https://github.com/Seeed-Studio/Seeed_Arduino_rpcWiFi) and the sprite drawing functions of [TFT_esPI](https://github.com/Bodmer/TFT_eSPI) in conjunction. These difficulties are outlined in the [Sprint #2 Challenges](https://git.chalmers.se/courses/dit113/2023/group-15/terminarium/-/wikis/Sprint-2-Challenges)



