You can develop for the [steward](Steward.md), [clients](Clients.md) and [things](Things.md).

##Developing for the steward

If you need to add a support for a consumer equipment talking some kind of industry, or manufacturer-specific protocol, which the steward [terms a native protocol](The-Thing-Architecture.md). Then you'll need to [understand how the steward](Steward.md) handles [devices](Devices.md). New devices speaking native protocols (rather than [Simple Thing Protocol](Simple-Thing-Protocol.md) or [Thing Sensor Reporting Protocol (TSRP)](Thing-Sensor-Report-Protocol.md)) can be added to the [[steward|Steward]] by [[creating a module|Devices]] with a path and name that conform to the [[Device Taxonomy|Devices]]. This module is detected and loaded by the steward during startup. 

##Developing clients

Building [clients](Clients.md) which talk to the [steward](Steward.md) is [pretty simple](Building-Simple-Clients.md) using [Websockets](http://en.wikipedia.org/wiki/WebSocket). The steward provides two main API endpoints accessible using secure web socket protocol on port 8888, advertising this service via zero-configuration networking ([mDNS](http://en.wikipedia.org/wiki/Multicast_DNS)).

![Screen shot](images/ios.lightbulbs.png)

Using these two end points you can both [monitor what is happening](Building-Simple-Clients.md) with your things—for instance changes in the weather or your front door opening—or send commands to [perform actions](Building-Simple-Clients.md), for instance to [turn all the lights in your house on or off](Clients.md).

##Developing things

![Wiring Diagram](images/dht-22.png)

Developing simple things which talk to the steward can be done in two ways. Either using the bi-directionally usinbg the websocket based [Simple Thing Protocol](Simple-Thing-Protocol.md) to provide control, or if you need to report readings only using the much simpler multicast UDP based [Thing Sensor Reporting Protocol (TSRP)](Thing-Sensor-Report-Protocol.md).