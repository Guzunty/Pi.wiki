Our apologies. The links below are broken and we can't figure out why. We'll get them back up as soon as possible.

Some example uses for a GuzuntyPI board:

# IO Expander
There are several alternate IO Expansion cores, providing output heavy, input heavy and balanced configurations depending on the needs of your project.

[[/Images/IMG_1798.jpg|width=500px]]

This image shows the 16o8i core driving 16 LEDs.

# LCD display driver
[[/Images/IMG_0016.jpg|width=500px]]

Drives an LCD display module using an open source linux framebuffer driver. Here you can see I've made a small daughter board to keep things tidy, but you can wire it up with a set of Female-Female DuPont jumpers instead. Find out more [[here|gz_lcd_driver waveform]].

# 7 segment driver
[[/Images/IMG_1789.jpg|width=500px]]

Drives a four digit, 7 segment LED display without CPU overhead.

# Pulse Width Modulation
[[/Images/IMG_1806.jpg|width=500px]]

Provides either 8 PWM outputs at 5 bit resolution or 4 PWMs at 8 bit resolution.

# Arduino interface
[[/Images/IMG_1795.jpg|width=500px]]

Allows programming and interaction with a 5 volt Arduino without risking damage to your Raspberry Pi. Here we're programming a bare bones arduino with only 6 wires of which two are supplying power to the ATMega MCU.