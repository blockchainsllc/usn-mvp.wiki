The Slock.it platform enables sharing of anything that can be remotely controlled or locked. You live in a small town and the next hardware store is within a one-hour drive distance? Just put that power drill in a box with a smart padlock and tell your neighbors for an extra income. Got a drone and can write an interface so that people can book and rent it for a couple of hours or days? Got it. The possibilities are only limited by the different local contexts.

## Index

1. [Choose the access control model](#choose-the-access-control-model)
   * [Slock.it Pi](#slockit-pi)
   * [Slock.it Cloud](#slockit-cloud)
2. Add a device
   * [Nuki Smart Lock](Nuki-Smart-Lock)
   * [Lockitron](Lockitron)
   * [TP-Link Smart Plug](TP-Link-Smart-Plugs-Setup)

## Choose the access control model

The USN is a decentralized sharing platform that is based on smart contracts running on the ethereum blockchain. To give the platform access to the smart devices that act in the physical world, like a door lock or power switch,
it must be connected to a computer that is connected to those devices and controls the access to them.

The Slock.it app supports two access control components, the decentralized model using the [Slock.it Pi](#slockit-pi) as a smart home hub and the centralized model using the [Slock.it Cloud](#slockit-cloud).

## Slock.it Pi 
It is a raspberry pi version 3, with a firmware provided by us. [Download the firmware here.](https://mvp.slock.it/download/usn-image-raspian.zip) 
This firmware provides the following components: 
- Ethereum client, [Parity](https://www.parity.io), that connects it to the blockchain.
- Home automation system, [Home-Assistant](https://home-assistant.io), for accessing smart devices.
- USN-Access-Control, Slock.it's special sauce, manages bookings and handles user requests.

If full decentralization and autonomy is your cup of tea follow the [Slock.it Pi setup](Set-up-the-Slock.it-Pi) guide.

The home automation system included [supports a great deal](https://home-assistant.io/components) of smart objects connected to it. Despite they should work with some tweaks from a technical user, only a small portion of those devices was tested by the Slock.it team.

Those are the devices we tested:

**Locks:** 
- [Lockitron](Lockitron)
- [Nuki Smart Lock](Nuki-Smart-Lock)

**Power Switches:**
- [TP-Link HS100](TP-Link-Smart-Plugs-Setup)


## Slock.it Cloud
Most smart devices manufacturers are already offering cloud-based access control, despite privacy and centralization concerns, no extra knowledge or hardware is required to use and benefit from this technology. It is the simplest and fastest way to start using the Slock.it app to share your assets.

The Slock.it cloud is still under development, we are planning to onboard other providers soon.

Those are the devices we tested:
- [Nuki Smart Lock](Nuki-Smart-Lock)
- [TP-Link HS100](TP-Link-Smart-Plugs-Setup)

## Start Sharing

1) Connect your slock with the Slock.it Test Sharing Economy:
- To connect your Nuki smart door lock, please follow the following instructions in the Slock.it app: Simon to add
To connect any other smart thing compatible with [home-assistant.io](https://home-assistant.io/components/), please go to Step 3
- Set up your personal physical blockchain connector:
Download the Slock.it image for your Raspberry PI 3 here: `**Simon link to add**`
Install the Slock.it image on your Raspberry PI. For installation, please follow the instructions in this video: Simon link to add

2) What do they need to do then? How to connect a smart thing with Slock.it?
List your smart thing in the Slock.it App:
What do the need to do? Step 1
Step 2, …
