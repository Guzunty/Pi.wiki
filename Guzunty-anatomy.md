Here is what all the pin groups are for:

[[/Images/annotated_top.png|width=500px]]

The blue pins to the right are the programming jumpers. The configurable pins are normally disconnected because those pins are dedicated to certain Raspberry Pi pins. If you either don't mind the RPi Pins being exposed on the connector or you want to use the board in a way that does not require SPI or a hardware clock, then you can reconfigure it by connecting and breaking links on the underside of the board to make these signals available. See the underside of the board below. In particular, if don't need to use the programming jumpers to route CPLD signals to the RPi GPIO, you can make GTS1(JP16), GTS2(JP17), GSR(JP18) and FB4_8(JP22) with no additional exposure to the Raspberry Pi.

Here is an unpopulated Guzunty printed circuit board.

[[/Images/top.png|width=500px]]
Component side.

[[/Images/bottom.png|width=500px]]
Solder side.