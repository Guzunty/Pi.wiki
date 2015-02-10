Guzunty will work with the new Raspberry Pi 2.

**However**, the new Pi locates its GPIO registers in a different area of memory than the previous model which breaks the BCM2835 library on which the Guzunty loader and demo programs depend.

**We have a solution** which will be released in the next few days. There are two things holding up the release at this time:

1) There is an issue with Pi 2 timer support in Raspbian, this is not under our control, but we're sure it will be addressed quickly since it is likely to affect quite a few applications. The symptoms are that an application which relies on the timer runs about 30 times *slower* on the Pi 2 (not faster as you might reasonably expect). This includes the Guzunty loader.

2) We need a little time to test the new software, in particular to ensure that it is backwards compatible with all the Raspberry Pis already out there. We'll be doing this in parallel while the wider Raspbian development team tackles issue 1, so there will be no delay in getting Pi 2 supported.

Thank you in advance for your patience.

**UPDATE** There is now a Github issue and a branch tracking this work. The issue number is #32 and the branch is "issue32". If you just can't wait, you can switch to this branch and pull the changes to your local Guzunty working folder. Then go to src/gz_load and type "make". This build should work with all Raspberry Pis, old and new. Please let us know if it does not by adding a comment to issue #32. This version of the software works around the timer issue (1) above by not delaying when toggling the JTAG TCK signal. This makes the load faster on Pi2s, but we don't yet know how stable this will be.

**UPDATE Feb 7th** Good progress has been made. The loader looks reliable and seems significantly faster on a Pi 2. Both clock and SPI interfaces in gzlib have been verified. We won't be posting further updates here, you can find out the state of progress by looking at issue #32 (click on the exclamation in a circle icon above on the right hand side).

**Update Feb 10th** Only specialised core testing is outstanding at this time, plus backward compatibility testing on older pre-B+ Pi's. An important thing to note is that SPI enabling is now changed in the new device tree based Raspbian. You now need to add "dtparam=spi=on" to your config.txt file in /boot to turn it on. We mention this because many Guzunty cores use SPI to exchange data with your Pi. Note also that the enhancements remain in the "issue32" branch. We don't want to promote to master until the fallout in the Raspbian upgrades has settled a bit, but we'll post here when that happens. Until that time, Pi2 users and those who enjoy life at the bleeding edge should use "git checkout issue32" to pull these latest enhancements.

The Guzunty team

[[Back|Home]]