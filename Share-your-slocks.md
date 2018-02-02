Our sharing platform is based on [smart contracts](https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial) running on the [ethereum](https://www.ethereum.org/) blockchain. To give the platform access to the smart devices that act in the physical world, like a door lock or power switch, it must be connected to a computer that is connected to those devices and controls the access to them.

The Slock.it app supports two access control components, the decentralized model using the [Slock.it Pi](#slockit-pi) as a smart home hub and the centralized model using the [Slock.it Cloud](#slockit-cloud). Learn more about the components [here](#choose-the-access-control-model).

## Use Cases
Rent meeting rooms, storage lockers, garages, houses and any space that can be locked with a smart lock.

Rent washing machines, coffee machines, projectors and anything that can be turned on/off with a smart power switch.

### Possible but not fully implemented yet

Live in a small town with a bad internet connection and the next hardware store is within a one-hour drive distance? Just put that power drill in a box with a smart padlock and tell your neighbors for an extra income.

Got a drone and can write an interface so that people can book and rent it for a couple of hours or days? Got it. 

The possibilities are only limited by the different local contexts.

## Choose the access control model
The Slock.it platform enables sharing of anything that can be remotely controlled or locked. It is decentralized, meaning it's infrastructure is not centered in one data-center controlled by us but it is processed in thousands, if not millions, regular user computers spread around the globe. Decentralization allows governance through democracy, competition, and many desired features but comes with challenges.

Blockchains can store data but it is expensive and suited for media and metadata. To search and index the metadata used to populate the Slocks in the app and integrate with smart device's cloud the Slock.it cloud was created. As an alternative to the centralized Slock.it cloud, we provide the Slock.it Pi image that can be used in [raspberry pi](https://www.raspberrypi.org/).

## Slock.it Pi 
It is a [raspberry pi](https://www.raspberrypi.org/) version 3, with a firmware provided by us. [Download the firmware here](https://mvp.slock.it/download/usn-image-raspian.zip) and proceed to [installing](https://github.com/slockit/usn-mvp/wiki/Set-up-the-Slock.it-Pi) it.

This [firmware](https://mvp.slock.it/download/usn-image-raspian.zip) provides the following components: 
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

### How to share