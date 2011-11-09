<h3>How can I achieve continuous logging?</h3>
There are multiple reports of users having problems with logs containing dropped characters at baud rates above 9600bps. Here are some tips and tricks to get more of your characters logged at higher baud rates.

*Format your card*
Remember to use a clean card with few or no files on it. A microSD card with 100MB worth of ZIP files or MP3s has a slower response time than an empty card.

*Use 9600 baud*
OpenLog has a limited amount of RAM (2048 bytes). When you send serial characters to OpenLog these characters get buffered. The SD spec allows an SD card to take up to 250ms to record a data block to flash memory.