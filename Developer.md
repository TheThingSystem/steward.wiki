You can develop for the [[steward|Steward]], [[clients|Clients]] and [[things|Things]].

##Developing for the steward



##Developing clients

Building [[clients|Clients]] which talk to the [[steward|Steward]] is [[pretty simple|Building-Simple-Clients]] using [Websockets](http://en.wikipedia.org/wiki/WebSocket). The steward provides two main API endpoints accessible using secure web socket protocol on port 8888, advertising this service via zero-configuration networking ([mDNS](http://en.wikipedia.org/wiki/Multicast_DNS)).

![Screen shot](images/ios.lightbulbs.png)

Using these two end points you can both [[monitor what is happening|Building-Simple-Clients]] with your things—for instance changes in the weather or your front door opening—or send commands to [[perform actions||Building-Simple-Clients]], for instance to [[turn all the lights in your house on or off|Clients]].

##Developing things

![Wiring Diagram](images/dht-22.png)

Developing simple things which talk to the steward can be done in two ways. Either using the bi-directionally usinbg the websocket based [[Simple Thing Protocol|Simple-Thing-Protocol]] to provide control, or if you need to report readings only using the much simpler multicast UDP based [[Thing Sensor Reporting Protocol (TSRP)|Thing-Sensor-Report-Protocol-(TSRP)]].