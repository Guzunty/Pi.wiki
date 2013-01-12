This core provides 24 outputs via and 1 direct input.

[[http://github.com/Guzunty/Pi/raw/master/src/gz_24o1I/gz_24o1I_wave.png|width=1200px]]

The upper 8 bits of output state can't be fitted into this image, but work similarly to the lower bits. Note that the output assignments reset when sel goes inactive (high), so you need to send all 24 bits in one transmission.