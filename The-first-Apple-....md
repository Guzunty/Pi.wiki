On the 16th November 2013 an Apple 1 computer, serial number 46 is going under the [hammer](http://www.breker.com/english/index.htm) in Cologne, Germany (click Press Release on the right hand side to go to the actual upcoming auction). These machines are extremely rare, only 200 were actually made, but they catapulted Steve Jobs and Steve Wozniak (not to mention the rest of the world) on a lifelong adventure.

Steve Wozniak's unique idea was to combine the functions of processor, keyboard and display into one product vastly simplifying computer design and reducing the cost. It was the beginning of the revolution we have witnessed over the past 40 years.

Apple 1, number 46 is expected to raise up to half a million Euros. However, *you* can experience the excitement of those early days for *FREE* using just your Raspberry Pi.

Starting from a clean new install of Raspbian, here's how:

Get the java RXTX serial library

`sudo apt-get install librxtx-java`

For some reason, the Apple 1 emulator expects the RXTX library to have a different name than the one apt-get installs. We fix this with a symbolic link.

`sudo ln -s /usr/lib/jni/librxtxSerial.so /usr/lib/jni/rxtxSerial.so`

Now download Ken Wessens excellent Apple 1 emulator from [here](http://school.anhb.uwa.edu.au/personalpages/kwessen/apple1/Krusader.htm):
The download link you want is *The Krusader Toolkit*. You may also want to grab the user manual while you are there.

Unpack the zip file somewhere convenient.

Change directory into the unpacked folder:

`cd ktk`

Now you can run the emulator:

`java -cp ktk.jar:/usr/share/java/RXTXcomm.jar -Djava.library.path=/usr/lib/jni krusader.editor.KrusaderEditor`

The emulator starts:

[[/Images/Emulator.png|width=500px]]

Slow? You bet, so is the Real Thing! Just be glad you can experience computing on a Raspberry Pi. Yours cost $35, the Apple 1 cost $666!