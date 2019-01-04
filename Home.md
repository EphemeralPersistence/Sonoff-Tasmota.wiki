Welcome to the EphemeralPersistence fork of the awesome [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota) project.

# Why
This is a fork of the arendst/Sonoff-Tasmota that started off as an experiment in testing support for a KingArt-N1 (see my [notes on the model here](https://github.com/EphemeralPersistence/Sonoff-Tasmota/wiki/KingArt-N1). ) touch panel (that required an app called EweLink to operate).  In the grand world of [IoT](https://en.wikipedia.org/wiki/Internet_of_things) (ofc where the 's' stands for Security, and the 'p' for Privacy... yeah novel concept in today's world...) - the fun begins with just wanting to use in a local network, I like to still be able to use a switch if the internet is down... thanks Alexa.
Hence 👍  sonoff-tasmota, OpenHab, RaspberryPi's, Mikrotiks, and all the awesome foundation work of the tech that underpins tech today, minus all the weird and invasive random internet tethers.

### History.. (ignore)
This project started with a PhP (yep, don't ask) homebrew into implementing what [SonOff-OTA](https://github.com/mirko/SonOTA) did, just bespoke and privately - I hit the same wall on with ITead 'fixing' the unsecure-ssl(usl??) hole that allowed custom firmware updates to be loaded (a'la tasmota).  So, when that all went all whompus the serious hat got put on, the soldering iron pulled out, and the screws fell out of the touch-panel.

# What
Right.. So, after adding the module support for the KingArt-N1 and reprogramming some units this project branched into a host extra works:
* Controlling the status LED (the touch panel illumination is separate from the status LED) - the EewLink app could allow the LED to be disabled - added similar functionality
* WebServer user controls.  If sonoff-tasmota was built with a server password then there was no easy way to get to the other ADMIN/USER interface - this adds a user/password login (.. will be changeable later) to allow easy switching via a 'logout' option (web top right) to then login and access the device as either the user or admin.
* LED blink patterns.  Because the KingArt unit's LED is a separate status indicator this reworks the led blinking implementation to add blink patterns support that are easily extended for any reporting functionality (pattern and speed).

# Okay then..
Mostly, this is a capture of a live experiment and study-in of the sonoff-tasmota code base - tweaking bits while going along.
If anything useful or worthy crops up in this I'll send a pull req I guess.

# Next
* Next on the bucket list is switching response performance.. there is a slightly longer than is comfortable delay in a button triggered switching option because of the multi-button-press features.  Several very valid reasons, but I figure that combining the blink patterns with the existing concept of config modes could help.
* Making the multi-button-press interactions slightly less break-worthy, ie: kid fiddle and play resistent >D  (these are light switches after all)
* Probably more webserver related work, options for static settings etc for non-DHCP setups, more 'built-in' config exposure etc.

# Achieved
* Customised Sonoff-Tasmota in KingArt-N1 panels replacing all light switches 
* Private (local) OpenHab server + MQTT broker + private smartdevice home network
* A home that feels like its edging toward the 21st century (and also a/be-mused family and guests)

Till the next update
/ciao