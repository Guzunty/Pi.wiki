**If you do not see a suitable core below, please raise a 'new core request' issue with a description of your requirement in the body of the issue.** To do this, click the Issues button on the right (it's the one with an exclamation in a circle) and click on 'New Issue' to get started.

For each available core, there are two links. 'fitter report' links to a report on what resources were used, and what the pinouts are. Near the end of the report is an ascii art rendering of the chip with a legend showing which signals are assigned where. Unused pins are labeled 'KPR' (for 'Keeper'). However, a Guzunty user is more interested in the 'Loc' column in the Outputs and Inputs tables. These id codes match with the labels on the Guzunty PCB.

The 'wave' link shows you a waveform view, a logic analyser like view of the signals as they change over time under control of the test bench (every core has a test bench). Each waveform is accompanied by some comments explaining what is going on.

**Output heavy**
* gz_25o.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_25o/gz_25o.rpt) - [[wave|gz_25o waveform]]
* gz_24o1I.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_24o1I/gz_24o1I.rpt) - [[wave|gz_24o1I waveform]]
* gz_16o8i.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_16o8i/gz_16o8i.rpt) - [[wave|gz_16o8i waveform]]

**Input heavy**
* gz_16i8o.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_16i8o/gz_16i8o.rpt) - [[wave|gz_16i8o waveform]]
* gz_24i1O.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_24i1O/gz_24i1O.rpt) - [[wave|gz_24i1O waveform]]
* gz_25i.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_25i/gz_25i.rpt) - [[wave|gz_25i waveform]]

**Pulse Width Modulation**
* gz_4p8o8i.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_4p8o8i/gz_4p8o8i.rpt) - [[wave|gz_4p8o8i waveform]]
* gz_8p8i.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_8p8i/gz_8p8i.rpt) - [[wave|gz_8p8i waveform]]
* gz_4s8o8i.xsvf - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_4s8o8i/gz_4s8o8i.rpt) - [[wave|gz_4s8o8i waveform]]

LEGEND: o = output, i = input, p = pwm, s = servo - Upper case means direct IO not via SPI

**Specialised cores**
* gz_led_driver.xsvf - 4 digit, 7 segment led display driver - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_led_driver/gzleddrvr.rpt) - [[wave|gz_led_driver waveform]]
* gz_test.xsvf       - Simple clock divider test pattern - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_test/gz_test.rpt) - [[wave|gz_test waveform]]
* gz_arduino.xsvf    - Enables 5v Arduino programming and interfacing - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_arduino/gz_arduino.rpt) - [[wave|gz_arduino waveform]]
* gz_lcd_driver.xsvf - Drives popular LCD touch screens while leaving GPIOs to spare. Flexible build configuration recommended for this one. - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_lcd/gz_lcd.rpt) - [[wave|gz_lcd_driver waveform]]
* gz_ppm.xsvf - One for Radio Control fans. Reads a common PPM signal from an RC receiver and provides decoded values for the Pi to read on the SPI bus. - [fitter report](https://github.com/Guzunty/Pi/raw/master/src/gz_ppm/gz_ppm.rpt) - [[wave|gz_ppm waveform]]