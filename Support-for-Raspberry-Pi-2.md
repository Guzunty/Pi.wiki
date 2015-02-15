Guzunty works with the new Raspberry Pi 2.

Wow! After a hectic week testing our source and cores with every Pi we could lay hands on, we're pleased to announce that we have upstreamed the changes to support Pi 2.

The current master is now suitable for any Raspberry Pi, old or new. If you should find something that does not work, please raise an issue (Exclamation mark in a circle upper right here) and we'll be all over it.

Update: The lcd driver core is tested and working on Pi A+, B+. We have no reason to believe the display core will not work on other older Pi models, testing will be completed on these soon. This work is being tracked under issue #36.

**IMPORTANT** When testing the LCD display on Pi 2 I noticed the Pi complaining about below nominal voltage, but the display was working as expected. A 2A power supply resolved the voltage warnings, but on reset the following day, the display stopped functioning on any Pi. It could be that the unit was failing anyway and I have ordered a new unit to establish if this was the case. It will take a few weeks for this to arrive, but in the meantime, you should proceed with extreme caution connecting the Sainsmart 320 x 240 display + daughter card to a Raspberry Pi 2. 

Enjoy your Guzunti and Pis of all vintages!

The Guzunty team

[[Back|Home]]