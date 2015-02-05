Guzunty will work with the new Raspberry Pi 2.

**However**, the new Pi locates its GPIO registers in a different area of memory than the previous model which breaks the BCM2835 library on which the Guzunty loader and demo programs depend.

**We have a solution** which will be released in the next few days. There are two things holding up the release at this time:

1) There is an issue with Pi 2 timer support in Raspbian, this is not under our control, but we're sure it will be addressed quickly since it is likely to affect quite a few applications. The symptoms are that an application which relies on the timer runs about 30 times *slower* on the Pi 2 (not faster as you might reasonably expect). This includes the Guzunty loader.

2) We need a little time to test the new software, in particular to ensure that it is backwards compatible with all the Raspberry Pis already out there. We'll be doing this in parallel while the wider Raspbian development team tackles issue 1, so there will be no delay in getting Pi 2 supported.

Thank you in advance for your patience.

The Guzunty team

[[<< Back|Home]]