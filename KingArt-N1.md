# KingArt-N1
This is a relatively cheap Premium glass fronted touch panel, looks good when installed too.  This unit is interesting as it is one of the thinnest modules I've found, 35mm total (including the front panel!) - which means that it fits inside the 25mm depth UK fittings.  👍 
 
![front](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-module.jpeg)


### Features
* ESP8285 micro
* blue status LED (micro controlled)
* separate touch IC controlled switch status indicators (blue and red)
* 2A mains relay.. ~tho the specs all state 2200W rating, I'm going to pull a base apart to see what relay is actually in there.~ **Confirmed 10A/250VAC relay** ... _I wouldn't push it tho._

![front](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-module-front1.jpeg)
![rear](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-module-rear1.jpeg)
![base front](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-powerRelay-front.jpeg)
![base rear](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-powerRelay-rear.jpeg)

This board has facility for the RF interface as well - different model.. not of interest tho.

### Touch IC
This board uses an interesting capacitive touch control IC 

![front](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/img-IC-TW8001-notes1.png)

See : [TechWave - TW8001](https://translate.googleusercontent.com/translate_c?depth=1&hl=en&prev=search&rurl=translate.google.com&sl=zh-CN&sp=nmt4&u=http://www.techwaveltd.com.cn/content/%3F43.html&xid=17259,15700021,15700124,15700186,15700190,15700201,15700237,15700240,15700248&usg=ALkJrhjd4Qk_rQGiJLNJdAEqSnQL1YG0mA), 
it does have much  (if any) in way of public datasheets.

Luckily the IO for the device seems pretty generic for these devices.

Something interesting, that this IC manages touch switching as well a red and blue touch status LEDs 
* blue : idle/off
* red+blue  : active/on

The TW8001 is also linked to a red error indicator led that is co-located with EPS8285's blue status indicator.
* if the touch is held for +30s the touch shows an error state (red LED) and resets - useful if you replace the front panel and it needs to recalibrate.

# Reprogramming
This should run with vanilla sonoff-tasmota, however I wanted more control over the status LED (specifically to be able to disable it) - leading onto this project!

# Mods
Going to hav a close look at the relay circuit, may add a protection diode on relay, something like a 1N4001 (cheap,fast and simple :P) - extend the life of the device. 
