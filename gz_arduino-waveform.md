This core is programmed in a straight through configuration.

When sel is low, it passes the arduino programming signals, miso, mosi, sclk and rst straight through from the equivalent pins on the Raspberry Pi. When sel is high, rst is high and the miso, mosi and sclk signals are tri-stated. 

From the perspective of the Raspberry Pi, this design works exactly the same way as programming the ATMega chip on a Gertboard. See Gordon Henderson's most excellent tutorials [here](https://projects.drogon.net/raspberry-pi/gertboard/arduino-ide-installation-isp/). 