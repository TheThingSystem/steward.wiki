The home has evolved from one computer in a back room to a network of computing devices all over the house. Many of these are user-facing devices, such as tablets, laptops, and desktops. However increasingly, the home network has a number of special-purpose devices—things—that turns the home network into a network not just for the user, but for their devices; a network of things.

##Philosophy

But the trouble with these things is that none of them talk to each other. They might be informing us, quantifying the world around us and allowing us to make better decisions, but it's still us that has to make the decisions, and the more things there are, the more decisions there are to make.

The Internet of Things isn't really connected together, not like the other Internet, the digital one. Right now its a series of (mostly proprietary) islands that don't talk to each other.

The Thing System is a set of software components and network protocols that changes that. Our [[steward|Steward]] software is written in [node.js](http://nodejs.org) making it both portable and easily extensible. It can run on your laptop, or fit onto a small single board computer like the [[Raspberry Pi|Raspberry-Pi]].

The design and architecture of the system is [[governed by the philosophy|Philosophy]] that home automation should revolve around rules in which things observe events, and in response other things perform tasks.

##Architecture

![text](wiki/images/thing.architecture.png)

The _steward_ is at the heart of the system and connects to [Things](03_Knapsack.md) in your home, whether those things are media players such as the Roku or the Apple TV, your Nest thermostat, your INSTEON home control system, or your Philips Hue lightbulbs–whether your things are connected together via Wi-Fi, Zigbee, Z-Wave, USB or Bluetooth LE. The steward will find them and bring them together so they can talk to one another and perform [magic](02_Magic.md).

##Magic

If you've read our philosophy document you'll know that what we're about is reducing friction for the user. Things should work like magic. The more buttons, switches, dials and other interface elements that stand between the user and their thing doing what they expect it to do, when they expect it to, makes the thing harder to use-it increases the friction between the user and their thing.

There is very little point automating your home if you end up with a home that's harder to use afterwards than it was before. If your lights are harder to use, or you have to think about what state they're in before flipping a wall switch you've not made your life simpler, you've made it just a little bit harder.

You don't want to have to think about that, you want it all to [[work like magic|Magic]]. That's our goal

##Installation and Getting Started

The first thing you'll need to do, whether you're a user or a developer is [install](Installation.md) and [start](Running.md) the _steward_ software.

If you are a _prosumer_ or a developer, then you may find the [Thing Philosophy](01_Philosophy.md) enlightening.

##The Cloud

You can access your steward [from cloud](Rendezvous.md)

###For Developers

There are three main tracks for developing for the Thing System

* Developing for the [steward](Developer/00_Steward.md).

* Developing [third-party "things"](Developer/Things/00_Introduction.md) which talk to the steward

* Developing [client software](Developer/Clients/00_Introduction.md), and [magic](Developer/Clients/02_Magic.md).

However, before getting started, you should probably read about the [architecture](02_Architecture.md).