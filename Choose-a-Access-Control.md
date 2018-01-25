The USN is decentralized sharing plat form, which is based on smart contracts running on a ethereum blockchain. But in order to actual enforce these contracts,  access-control-component is needed. 
We, as slock.it are offering 2 different kind of Access control:

## 1. The Peer 
In the MVP the Peer is a raspberry pi, with a firmware provided by us. (downloadable [here](https://mvp.slock.it/download/usn-image-raspian.zip) ). This firmware provides 3 components: 
- a client node (parity) in order to connect to the ethereum blockchain.
- a Home Automation System (HAS), for accessing IOT-Devices
- a USN-Access-Control, which is managing Bookings and handles and executes the messages from the network.

This raspberry PI will then be 100% decentralized and not rely on any server. In order to set up this peer, please follow [these steps](./Set-up-the-USN-Peer).


### 2. The Cloud
Since a lot of manufactures of devices are already offering cloud-based access control, we decided to   