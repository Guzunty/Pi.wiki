When the sel signal goes low, the core accepts a bit stream on the mosi signal and sets the appropriate outputs. Only the hi byte is significant, the low byte is ignored. The testbench sends in a number of bytes and also changes the inputs. You can see the output bitstream change on the miso signal when the inputs change.
 
[[http://github.com/Guzunty/Pi/raw/master/src/gz_4p8o8i/gz_4p8o8i_wave.png|width=1200px]]

Note that as for the other cores with outputs, they are updated immediately as the bits come in. This results in a one serial clock (sclk) skew on each output bit.