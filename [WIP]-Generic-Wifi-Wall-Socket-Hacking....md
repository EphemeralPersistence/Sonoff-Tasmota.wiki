# Generic Wall Socket

Right.. grabbed a 2 point wall socket off Amazon, who wants to use stock firmware :D  Not here!


# Breakdown 
* The rocker switches for the sockets are momentary switches - so all powered states for the sockets MUST be digitally controlled and cannot be manually overridden.

Cracking open the case... we have a micro board attached to the main device interface circuit.  This board looks like it was hand soldered...
* Using a bog standard ESP8285 setup
![](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/mg-wall-socket-uP-annot_cr.jpg)

All local digital power, USB power and relay switching lives on the main pcb.

![](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-wall-socket-pcb-top.jpeg)

![](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-wall-socket-pcb-annot_cr.jpg)

This circuit looks pretty simple.  There is little deviation from the basic 'standard' configuration.
Notes:
* Relay status LEDs appear to be linked to the IO switched drain for the relays, so there is a 'hard' indicator for the socket.
* Fitted with 15A 250VAC relays
* 2 x USB power out - checking soldering here, there's what looks like a solder bridge between port1 Gnd<-->DataLine - very odd.. or just bad workmanship
* There is a fuse for the digital control board.. which is nice to know

![](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-wall-socket-pins.jpg)

# Programming
So far all the basics check out..  next is to solder up and attempt some hacking.
