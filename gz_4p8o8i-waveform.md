To control the PWM outputs, write the PWM number (0 - 3) to the SPI, then write a duty cycle value (0 - 255). To control the 8 ouputs, select the output register by writing 4 to the SPI, then follow with an 8 bit value to set the I/O. For a discussion about PWM operation see this [[wave|gz_8p8i waveform]] page.
 
[[https://github.com/Guzunty/Pi/raw/master/src/gz_4p8o8i/gz_4p8o8i_wave.png|width=1200px]]

Note that as for the other cores with outputs, they are updated immediately as the bits come in. This results in a one serial clock (sclk) skew on each output bit.

[[https://github.com/Guzunty/Pi/raw/master/src/gz_4p8o8i/pwm0.png|width=300px]].
[[https://github.com/Guzunty/Pi/raw/master/src/gz_4p8o8i/pwm1.png|width=300px]]

Here is an oscilloscope trace for PWM 0 at two different duty cycle values.