# About

Dsmrd is a daemon to read out the P1 port of dutch smart meter systems. It is compliant to the DSMR Companion standard v5.1 and earlier versions of the protocol. Dsmrd also incorporates a small web server that can be used to watch the meter from remote PC and/or smartphone and tablet.

Currently dsmr runs on Linux, including Raspberry PI (https://www.raspberrypi.org/) w/ Raspbian, and FreeBSD.

Warning: as this is a very new project, it has not been tried on a wide variety of smart meters yet! Should you encounter any problems during building, running or receive errors or warnings in the log, please mail me (mailto:info@dsmrd.org) and I will take a look at it. My goal is of course to support as many meters as possible!

# Features

* Runs as Linux daemon background process
* Fast portable C code
* Synchronous I/O event scheduler
* Compliant DSMR decoder, up to version 5.1 of the DSMR P1 Companion Standard
* Strict protocol decoder, much checking
* CRC checking to avoid bit errors
* Built-in HTTP 1.1 miniature webserver
* REST API for easy integration into home automation
* Logging to standard syslog daemon factility
* Logs extensive debugging information
* Configurable serial port parameters

# Download

Dsmrd is currently only available as source download.

Grab the latest source download here:
* https://github.com/dsmrd/dsmrd/releases/latest

# Build from source

dsmrd build process is similar to other GNU style packages:
* unpack the sources and cd into the directory
* run './configure'
* run 'make' to build the package
* run 'make install' to install the package into the default location

You can now start the daemon by running 'dsmrd'.

# Info on P1-to-USB converter cable

Off course I fabricated my own contraption. You can find more information here:
* https://www.domoticz.com/forum/viewtopic.php?f=14&t=4970&p=72726#p72726
* http://gejanssen.com/howto/Slimme-meter-uitlezen/
* http://www.quassi.nl/2015/01/03/read-data-from-the-landis-gyr-e350-smart-meter/
* http://gathering.tweakers.net/forum/list_messages/1578510
* http://domoticx.com/p1-poort-slimme-meter-uitlezen-hardware/
* http://www.maartendamen.com/2012/04/new-smart-meter-installed-iskra-me382-and-landis-gyr-gasmeter-e06140/
