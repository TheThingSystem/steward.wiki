You can develop for the [[steward|Steward]], [[clients|Clients]] and [[things|Things]].

##Developing for the steward



##Developing clients

Building [[clients|Clients]] which talk to the [[steward|Steward]] is [[pretty simple|Building-Simple-Clients]] using [Websockets](http://en.wikipedia.org/wiki/WebSocket).

##Developing things

![Wiring Diagram](images/dht-22.png)

Developing simple things which talk to the steward can be done in two ways. Either using the bi-directionally usinbg the websocket based [[Simple Thing Protocol|Simple-Thing-Protocol]] to provide control, or if you need to report readings only using the much simpler multicast UDP based [[Thing Sensor Reporting Protocol (TSRP)|Thing-Sensor-Report-Protocol-(TSRP)]].
