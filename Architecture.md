# The Thing Architecture

The [[philosophy behind the architecture|Philosophy]] describes the way we think about the Internet of Things and home automation systems, and informs our approach to the problem.

![Architecture Diagram](images/thing.architecture.png)

The [[steward|Steward]] is the center of the system, [[monitoring|Thing-Sensor-Report-Protocol-(TSRP)]] and [[controlling|Simple-Thing-Protocol]] all sorts of [[things|Things]], according to the directives it receives from various [[clients|Clients]].

__Developers: the links in the remainder of this document will take you to the relevant API information.__

## Communicating with Things

There are three different _protocols_ that the steward uses to communicate with a thing:

* Most consumer equipment implements some kind of industry-or manufacturer-specific protocol, which the steward terms a _native protocol_. Examples of this include Zigbee, Z-Wave, INSTEON, DASH7, and so on. The [[steward|Steward]] implements many of these as native protocols. If a particular native protocol isn't supported, then a developer must write a [[device driver|Devices]] for the [[steward|Steward]] to support it.

* Smart devices have a programmable environment. Examples of this include smart phones, tablets, and the things that attach to them, such as Motrr's Galileo, Romotive's Romo, the Swivl, and so on. The steward implements the [[Simple Thing Protocol|Simple-Thing-Protocol]] to communicate with these things. The repository contains client examples for Arduino, node.js and iOS to help developers add the [[Simple Thing Protocol|Simple-Thing-Protocol]] to their applications for these platforms.

* Finally, some things don't have any networking or programming capabilities whatsoever. Examples of this are typically small sensors. In order to "network" things like this, a _maker_ attaches an expansion board termed a _shield_, that contains an inexpensive processor, network interface, and sensor plug. The steward implements the [[Thing Sensor Reporting Protocol|Thing-Sensor-Report-Protocol-(TSRP)]] to listen for traffic from these things. The repository contains client examples for the Arduino and iOS to help developers add the TSRP to sensors.

## Communicating with Clients

There are three different kinds of clients that the steward interacts with:

* Native clients are platform-specific (e.g., Android, iOS, and so on).The steward implements a comprehensive set of web services to allow a client to monitor and control [[things|Devices]], [[actors|Actors]], [[activities|Activities]], and the [[steward|Steward]].

* The steward serves HTML5 files for browsers. The repository contains various HTML5 clients for different tasks.

* _Apprentices_ differ from the other two kinds of clients in that once configured they operate autonomously from the user. Each apprentice implements a particular kind of [[magic|Implementing Magic]]. For example, a "vacation apprentice" might monitor when you turn on (or adjust) the lighting in your home. When you tell the apprentice that you are going on vacation, it then emulates that same behavior.

Typically, an apprentice starts with by asking a couple of questions in order to construct a _prefab_.
A prefab is an internal structure used by the apprentice in order to guide future actions. For example, a "lighting apprentice" might start by asking you to group the lights in your home into natural units (such as "living room", "entry way", and so on).

## Communicating with the Cloud

The steward implements the _hidden server_ side of a [[rendezvous protocol|Rendezvous]]. What that means is that you can have the steward listen for traffic on the Internet while sitting behind your home firewall.

The steward implements a robust [[security model|The-Security-Model]], so clients are required to use either _https_ or _wss_ (secure web sockets) to connect to the steward, and then authenticate themselves using a time-based OTP system. Future implementations of the steward are planned to support _ssh_ in addition to _https_ and _wss_.