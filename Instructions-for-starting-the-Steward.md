In the _steward_ directory type

    sudo ./run.sh

When the _steward_ starts, it will automatically discover devices via a variety of mechanisms:

* It will look on all attached networks for things via [SSDP](http://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol),
[TCP port scanning](http://en.wikipedia.org/wiki/Port_scanning#TCP_scanning),
and [MAC address prefixes](http://en.wikipedia.org/wiki/Organizationally_Unique_Identifier).

* It will look for [Bluetooth low energy](http://en.wikipedia.org/wiki/Bluetooth_low_energy) things.

* It will look for USB things.

The steward also needs your help.
When the steward starts from scratch, it doesn't know it's physical location.
In order to calculate solar events such as sunrise, it needs to know it's physical coordinates.

Normally, when the first client does a successful _tap_, it will ask you for permission to configure the steward with location and other information. However, the _tap_ isn't implemented yet; so, at least for now, you will need to configure the steward using the d3 example client to create a "place" [[actor|Actors]] with this information.

### What does the run.sh do?

The _run.sh_ script does three things:

* The script changes the group/permissions for _/dev/bpf*_ and flushes the arp caches. The steward runs libpcap in order to examine arp traffic. On most systems, the Berkeley Packet Filter (bpf) is used by [libpcap](http://www.tcpdump.org) in order to capture network traffic. In turn, _libpcap_ reads from devices named _/dev/bpf*_ - so these files need to be readable by the steward. The _run.sh_ script assumes that the steward is running under group _admin_, so that's what it changes the group to.

* The script reads the _nvm_ initialization script in order to set the environment for _node.js_.

* The script runs the _node_ program on the _index.js_ file and the steward begins.

You will probably want to customize this script for yourself. When the script starts, it will bring a lot of stuff on the console. Over time, the verbosity will decrease, but for now, it should give comfort...

## Authentication

The first time you start the steward you'll need to create a user account. Go to

     https://steward.local:8888/client.html

and follow the instructions to create a user account. You can then use this to authenticate to the steward in future.

## Monitoring

When the steward starts, it will be listening for https traffic on port 8888 and http traffic on 8887. If you are using the loopback interface (e.g., on a desktop system such as your Mac), then start by visiting

        http://127.0.0.1:8887/

Otherwise, if you are using the LAN interface (e.g., on an embedded system such as your RPi), then start by visiting

        https://steward.local:8888/

__If warned about the certificate as being untrusted, please be sure to "permanently accept" the certificate as valid for the associated IP address__

Regardless of whether you are using http to the loopback address, or https to the LAN address, you will be presented with the d3 example client.

![d3 example client](images/d3.3.png)


_NOTE: If you have Philips' Hue light bulbs, remember to push the pairing button on the hub at this point to advertise to allow the steward to talk to your light bulbs. You should also go ahead and dismiss the red popup along the top of the client._

_NOTE: If you are not logged in to the steward on 127.0.0.1 (i.e. localhost) and instead you're logged on via the LAN you will initially be in read-only mode. You'll need to push the CHANGE LOGIN button at the top left to authenticate to the steward._

From here you can click on individual things, like for instance a light bulb, and be offered some basic controls,

![d3 example client](images/d3.4.png)
![d3 example client](images/d3.5.png)

to be clear the d3 client only exposes a small subset of the [[steward|Steward]]'s abilities. You can take a more detailed look at what's going on by going to the console,

        http://127.0.0.1:8887/console.html

or

        https://steward.local:8888/console.html

![steward console](images/console.1.png)

where a full list of the available things and reports from them can be found.

For now at least if you want to control your things, you'll have to write your own [[clients|Clients]] or use the example clients provided.

[![Analytics](https://ga-beacon.appspot.com/UA-44378714-2/TheThingSystem/steward/wiki/Instructions-for-starting-the-Steward)](https://github.com/igrigorik/ga-beacon)