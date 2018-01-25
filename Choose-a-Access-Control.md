The USN is decentralized sharing plat form, which is based on smart contracts running on a ethereum blockchain. But in order to actual enforce these contracts,  access-control-component is needed. 
We, as slock.it are offering 2 different kind of Access control:

## 1. The Peer 
In the MVP the Peer is a raspberry pi, with a firmware provided by us. (downloadable [here](https://mvp.slock.it/download/usn-image-raspian.zip) ). This firmware provides 3 components: 
- a client node (parity) in order to connect to the ethereum blockchain.
- a Home Automation System (HAS), for accessing IOT-Devices
- a USN-Access-Control, which is managing Bookings and handles and executes the messages from the network.

This raspberry PI will then be 100% decentralized and not rely on any server. In order to set up this peer, please follow [these steps](./Set-up-the-USN-Peer).

The current image includes homeassistant as HAS, which support the following devices:

Locks: 
- [Lockitron](https://home-assistant.io/components/lock.lockitron/)
- [Nello](https://home-assistant.io/components/lock.nello/)
- [MQTT Lock](https://home-assistant.io/components/lock.mqtt/)
- [NUKI](https://home-assistant.io/components/lock.nuki/)
- [SESMAE](https://home-assistant.io/components/lock.sesame/)

For Power switches, please check this [List](https://home-assistant.io/components/#switch)


### 2. The Cloud
Since a lot of manufactures of smart devices are already offering cloud-based access control, we decided to also offer a solution, where no extra hardware (raspberry pi) is needed. 

OUr current Cloud-Solution starts with NUKI as smart-lock-provider, but we are planing to onboard other providers within the next weeks:

working:
- [NUKI](https://nuki.io/)

Planned:
- [TP-Link] (http://www.tp-link.com/en/products/details/cat-5258_HS110.html)