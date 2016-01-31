# Comandline options

* -D: No not daemonize
* -l &lt;line&gt;: Terminal line to use (default: ./tty)
* -s &lt;speed&gt;: Line speed - baud rate - to use (default: 115200)
* -p &lt;port&gt;: Port to run webserver on (default: 8888)
* -t: Not a terminal, do not configure
* -v: Verbose mode, use in combination with -D

Example:

        $ dsmrd -l /dev/ttyUSB0 -s 115200 -p 8888
