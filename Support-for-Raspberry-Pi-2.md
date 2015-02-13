Guzunty works with the new Raspberry Pi 2.

Wow! After a hectic week testing our source and cores with every Pi we could lay hands on, we're pleased to announce that we have upstreamed the changes to support Pi 2.

The current master is now suitable for any Raspberry Pi, old or new. If you should find something that does not work, please raise an issue (Exclamation mark in a circle upper right here) and we'll be all over it.

Note that we are not yet able to say that the lcd driver core is working. We have no reason to believe the display core will not work, the delay is because we need to perform major reconfiguration to get it to work with the new device tree based frame buffer driver. This work is being tracked under issue #36.

Enjoy your Guzunti and Pis of all vintages!

The Guzunty team

[[Back|Home]]