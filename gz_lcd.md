This core interfaces a touch screen LCD to the Raspberry Pi. To do this we once again leverage the SPI pins. Some LCD touchscreen modules use SPI to communicate with the host controller. If you have one of these, then you don't need a Guzunty. You can just wire it up directly to the SPI pins on the Raspberry Pi. All the lower cost LCD modules expose only a parallel interface, however, and this requires more pins than are available on the Raspberry Pi GPIO.

This core works with the wonderful linux framebuffer driver work by notro. You'll find his site [https://github.com/notro/fbtft|here].

The waveform shows the clocking in of the 16 bits to be sent to the display. When the last bit (bit zero) has been clocked in, the write signal goes high which causes the display to latch the 16 data bits. The display chip select is simply the SPI CS0 signal inverted.

[[http://github.com/Guzunty/Pi/raw/master/src/gz_lcd/gz_lcd_driver_wave.png|width=1200px]]

There are two additional signals required to drive the display, Command/Data (CD or RS) and Reset. These can be allocated to two additional GPIO pins. You tell the driver which pins with parameters when you start it using the modprobe command.