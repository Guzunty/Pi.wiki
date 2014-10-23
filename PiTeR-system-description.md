[[PiTeR Home|Say Hello to PiTeR]]

Here is my system diagram:

[[/Images/piter_system.png|width=500px]]

The Raspberry Pi cannot directly interface with the five volt ATMega device. Doing so would risk damage to the GPIO pins on the Pi. So I have a Guzunty CPLD to buffer the voltage levels.

[[/Images/piter_system_guzunty.png|width=500px]]

The CPLD also produces the signals that control my head servos and LEDs. It also provides a spare bidirectional serial link in case I get a GPS module added in the future.