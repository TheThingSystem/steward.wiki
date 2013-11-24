Here is the current implementation status of various third-party consumer devices:

## /device/climate

### [datasensinglab/air-quality](http://datasensinglab.com/dslstore/) - _complete_

### [ecobee/control](http://www.ecobee.com) - _complete_

### [koubachi/plant](http://koubachi.com) - _complete_
### [koubachi/sensor](http://koubachi.com) - _complete_

### [nest/control](http://nest.com) - _complete_ - thank you [@tmpvar](https://github.com/tmpvar) for the 'set' functionality!

### [netatmo/sensor](http://www.netatmo.com) - _complete_

### [oregon-scientific/sensor](http://www.oregonscientificstore.com) - _complete_
These require the RFXrec433 gateway:

* THGR122NX/THGR810: Wireless Temperature and Humidity Sensor

* THGN123N: Remote Thermo-Hygrometer Sensor

* THN132: Wireless Remote Temperature Sensor

* THGN132ES:Solar Thermo-Hygrometer Sensor

### [owl/{monitor,sensor}](http://www.theowl.com) - _complete_

### [yoctopuce/{co,light,meteo,voc}](http://www.yoctopuce.com) - _complete_


## /device/gateway/

### [hue/bridge](http://www.meethue.com) - _complete_

### [insteon/hub](http://www.insteon.com/2242-222-insteon-hub.html) - _need more devices to integrate_

### [insteon/smartlinc](http://www.insteon.com/2412N-smartlinc-central-controller.html) - _need more devices to integrate_

### [koubachi/cloud](http://koubachi.com) - _complete_

### [nest/cloud](http://nest.com) - _complete_

### [netatmo/cloud](http://www.netatmo.com) - _complete_

### [rfxrec433/usb](http://www.rfxcom.com/store/Receivers/12113) - _complete_

### [sonos/bridge](http://www.sonos.com/system) - _recognized_

### [telsa/cloud](http://www.teslamotors.com/) - _complete_

### [yoctopuce/{ethernet,virtual,wireless}](http://www.yoctopuce.com) - _complete_


## /device/indicator

### [text/mqtt](http://mqtt.org) - _complete_

### [text/prowl](http://www.prowlapp.com) - _complete_

### [text/xively](http://xively.com) - _complete_


## /device/lighting

### [blink1/led](http://thingm.com/products/blink-1.html) - _complete_

### [blinkstick/led](http://www.blinkstick.com) - _complete_

### [hue/{bloom,bulb,lightstrip}](http://www.meethue.com) - _complete_
You must press the center _pairing button_ to authorize the steward to talk to the Hue bridge.

### [insteon/led](http://www.insteon.com/bulb.html) - _complete_
Requires either the Insteon hub or SmartLinc.

### [robosmart/led](http://www.smarthome-labs.com) - _complete_

### [yoctopuce/{color,powercolor}](http://www.yoctopuce.com) - _complete_


## /device/media

### [appletv/video](https://developer.apple.com/) - _complete_ - thank you [@tmpvar](https://github.com/tmpvar)!
The API will report "track" information only if the API was used to play the media.

### [chromecast/video](http://www.google.com/chromecast) - _complete_ - thank you [@tmpvar](https://github.com/tmpvar)!

### [roku/video](http://www.roku.com) - _non-functional_ - thank you [@tmpvar](https://github.com/tmpvar) for verifying this!
The Roku API lacks monitoring calls (e.g., "what is running" or "what is it doing").

### [sonos/audio](http://www.sonos.com/system) - _complete_


## /device/motive

### [tesla/model-s](http://www.teslamotors.com/) - _complete_


## /device/presence

### fob/ble - any kind of BLE presence device
(e.g., the [Hippih](http://www.hippih.com/hipkey))

### [fob/hone](http://gethone.com) - _complete_

### [fob/inrange](http://www.usa.philips.com/c/App-enhanced-accessories/for-iphone-5-4s-the-new-ipad-aea1000_00/prd/en/) - _complete_

### [mobile/mqtt](http://mqttitude.org) - _complete_

### [reelyactive/tag](http://reelyactive.com) - _nearly complete_


## /device/sensor

### [owl/{electricity,solarpanels}](http://www.theowl.com) - _complete_

### [texas-instruments/sensortag](http://processors.wiki.ti.com/index.php/SensorTag_User_Guide) - _complete_ - thank you [@sandeepmistry](https://github.com/sandeepmistry)!
Be careful: you can exhaust the battery very quickly -- use this as a multi-function sensor, not a presence beacon.

### [wemo/motion](http://www.belkin.com/us/F7C028-APL/p/P-F7C028-APL/) - _complete_


## /device/switch

### [insteon/dimmer](http://www.insteon.com/2457D2-lamplinc-dual-band.html) - _complete_
Requires either the Insteon hub or SmartLinc.

### [insteon/onoff](http://www.insteon.com/2456s3-appliancelinc.html) - _complete_
Requires either the Insteon hub or SmartLinc.

### [wemo/onoff](http://www.belkin.com/us/F7C027/p/P-F7C027/) - _complete_


## /device/wearable

### [watch/cookoo](http://cookoowatch.com) - _complete_

### [watch/metawatch](http://shop.metawatch.com) - _complete_
