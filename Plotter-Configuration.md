* Using The Plotter As A Serial Device
  ** Connect the plotter to an RS232-to-USB adapter using a [[Plotter Cable]]
  ** Find the device name of your usbserial device. On Unix-Based systems like Mac OS X, Linux, or FreeBSD you can issue the command 'find /dev -name "tty.usb*"'
    *** Examples: /dev/tty.usbserial 
  ** Check to make sure the DIP switches on the plotter are set to be identical to the settings on your computer.
    *** Settings can be found on the [[Plotter Device Database]] page associated with the pen plotter you are using.
  ** Once you've found the device you can test plotter communication by issuing commands via the terminal
    ***  echo "COMMANDS" > /dev/usbserial