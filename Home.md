<h3>OpenLog - Open source data logging</h3>

!http://static.sparkfun.com/images/products/09530-01_i_ma.jpg! !http://cloud.github.com/downloads/sparkfun/OpenLog/OpenLog-UAV-M.jpg!
OpenLog by itself and OpenLog on a UAV logging flight data [Photo by "Jaron":http://www.rcgroups.com/forums/attachment.php?attachmentid=3132021].

OpenLog is a simple serial logger based on the ATmega328 running at 16MHz. The ATmega328 is able to talk to high capacity (tested up to 64GB) SD cards. The whole purpose of this logger was to create a logger that just powered up and worked. OpenLog ships with the standard (stk500v1) serial bootloader so you can load new firmware with a simple serial connection.

*I just want it to work* : Go to the "product page":http://www.sparkfun.com/commerce/product_info.php?products_id=9530 and buy OpenLog. We pre-program the device with latest firmware.

*I just want to use it* : Just power up OpenLog and by default (in v1.1 and above) OpenLog will log any serial text thrown at it. No commands, no configuration required. Just power up and go!

*How do I change the baud rate to 57600bps?* : On versions 1.6 and above, the easiest way is by editing the CONFIG.txt and change *9600* in the text file to *57600*. More information is available on the "command set":http://wiki.github.com/sparkfun/OpenLog/command-set page. If you have a previous version of the firmware (1.51 and below) you can easily change the baud rate from the *baud* system menu through the "command prompt":http://wiki.github.com/sparkfun/OpenLog/command-set.

*I am seeing dropped characters at 57600/115200bps. Why?*
Please see the "Continuous Logging":https://github.com/sparkfun/OpenLog/wiki/Continuous-Logging page.

*I don't know what baud rate I put it into! Help!* : ("RTFM":http://wiki.github.com/sparkfun/OpenLog/command-set) If you get OpenLog stuck into an unknown baudrate, there is a safety mechanism built-in. Tie the RX pin to ground and power up OpenLog. You should see the LEDs blink back and forth for 2 seconds, then blink in unison. Now power down OpenLog and remove the RX/GND  jumper. OpenLog is now reset to 9600bps. The escape command is reset to ctrl+z sent consecutively three times.

*What are the commands I can use?* : The command set is available "here":http://wiki.github.com/sparkfun/OpenLog/command-set. You can find the datasheet "here":http://wiki.github.com/sparkfun/OpenLog/datasheet.

*Known Issues* : Please see the "Issues":http://github.com/sparkfun/OpenLog/issues tab up above.

*I've got an OpenLog but it seems to have an older version of firmware. How do I get the latest features?* : See "How to upgrade the firmware":http://wiki.github.com/sparkfun/OpenLog/flashing-firmware.

*Where do I find what version of firmware my OpenLog has?* : From the command prompt type '*?*'. This will bring up the help menu. The firmware version is displayed at the top of the menu.

*So what is this place?* : This is the where the firmware is hosted so that users can download, modify, and give back improvements to the firmware.

*How do I use GitHub with Windows?* : We've written a "step by step tutorial":http://www.sparkfun.com/commerce/tutorial_info.php?tutorials_id=165 for Windows users on how to use TortoiseGit.

*How can I help?* : 
* Play with OpenLog
* Find problems
* Suggest improvements
* Fix them

One of the main reasons we created OpenLog was because we saw microSD cards (we call them SD cards from now on) dropping in price and increasing in size. Amazon [currently has](http://www.amazon.com/ref=nb_sb_noss_2?field-keywords=8%20microsd) 8GB microSD cards for ~$5. This is phenomenally cheap, but any card larger than 2GB requires SDHC support to be enabled and to actually go beyond 2G in one partition requires FAT32 support from the logger. Both FAT16 and FAT32 are automatically supported on OpenLog so you can use very large cards (1, 2, 4, 8, 16, 32, and 64GB cards have been tested).

Please help us with the documentation! We'd like OpenLog to be as easy to use as possible. If you're familiar with how OpenLog works, help us by contributing "issues":http://github.com/sparkfun/OpenLog/issues, recommending code improvements, or add to the documentation.

*OpenLog Wiki Pages:*
    * [[Command Set]]
    * [[Datasheet]]
    * [[Example Code]]
    * [[Continuous Logging]] 
    * [[Config File]]
    * [[Design Files]]
    * [[Flashing Firmware]]
    * [[Logger Comparison]]