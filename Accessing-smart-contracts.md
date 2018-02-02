For the MVP all contracts are deployed on the ethereum [kovan-testnet](https://kovan.etherscan.io/). Of course once we are at the release stage they will most likely all be on the public chain.

## Tools

In order to watch, read or even call function in the contracts, you can use the Slock.it App, or do it directly, by using 
- [MEW](https://www.myetherwallet.com/#contracts)
- [Mist](https://github.com/ethereum/mist/releases)
- [Parity](https://paritytech.github.io/wiki/Basic-Usage)
- or integrate by using the [web3](https://web3js.readthedocs.io/en/1.0/getting-started.html) or other libraries directly

**Important**: Make sure you node is synced with the kovan-network! 

But in all cases you will always need the ABI and the contract address (which you will find below)

## Overview

![](https://raw.githubusercontent.com/slockit/usn-mvp/develop/images/Contracts.png)

It all starts by registering the names in the ENS-Contract:

### ENS
For more information about the ENS-System, please read [here](http://docs.ens.domains/en/latest/)

Source: [ENS.sol](https://github.com/slockit/usn-mvp/blob/develop/contracts/ENS/AbstractENS.sol)

Contract: [0xcFd852dCed8906E20308084C4d49b66E2EE1765B](https://kovan.etherscan.io/address/0xcFd852dCed8906E20308084C4d49b66E2EE1765B)

ABI: 
```javascript
[{"constant":true,"inputs":[{"name":"_node","type":"bytes32"}],"name":"resolver","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"_node","type":"bytes32"}],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_label","type":"bytes32"},{"name":"_owner","type":"address"}],"name":"setSubnodeOwner","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_ttl","type":"uint64"}],"name":"setTTL","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"_node","type":"bytes32"}],"name":"ttl","outputs":[{"name":"","type":"uint64"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_resolver","type":"address"}],"name":"setResolver","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_owner","type":"address"}],"name":"setOwner","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":true,"name":"_label","type":"bytes32"},{"indexed":false,"name":"_owner","type":"address"}],"name":"NewOwner","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":false,"name":"_owner","type":"address"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":false,"name":"_resolver","type":"address"}],"name":"NewResolver","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":false,"name":"_ttl","type":"uint64"}],"name":"NewTTL","type":"event"}]
```

### USNResolver

The USNResolver is responsible for resolving names registered in the ENS to contract addresses. So every registered contract needs to add its address here. This contract also holds a whitelist for different kind of SlockContracts.

Source: [USNResolver.sol](https://github.com/slockit/usn-mvp/blob/develop/contracts/ENS/USNResolver.sol)

Contract: [0xcFd852dCed8906E20308084C4d49b66E2EE1765B](https://kovan.etherscan.io/address/0xcFd852dCed8906E20308084C4d49b66E2EE1765B)

ABI:

```javascript
[{"constant":true,"inputs":[{"name":"_interfaceID","type":"bytes4"}],"name":"supportsInterface","outputs":[{"name":"","type":"bool"}],"payable":false,"stateMutability":"pure","type":"function"},{"constant":true,"inputs":[{"name":"_nodeID","type":"bytes32"}],"name":"addrAndChain","outputs":[{"name":"contractAddress","type":"address"},{"name":"chainId","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"_addr","type":"address"}],"name":"getCodeAt","outputs":[{"name":"o_code","type":"bytes"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"_address","type":"address"}],"name":"isWhitelisted","outputs":[{"name":"","type":"bool"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"_nodeID","type":"bytes32"}],"name":"addr","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"ens","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_codeHash","type":"bytes32"},{"name":"_allow","type":"bool"}],"name":"setWhitelistedCode","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_subnode","type":"bytes32"},{"name":"_newAddress","type":"address"},{"name":"_chainIPFS","type":"bytes32"}],"name":"setAddressInChain","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"chain","outputs":[{"name":"","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_id","type":"bytes4"},{"name":"_lib","type":"address"}],"name":"setLib","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_address","type":"address"},{"name":"_allow","type":"bool"}],"name":"setWhitelisted","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"changeOwner","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"whitelist","outputs":[{"name":"","type":"bool"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"objects","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_subnode","type":"bytes32"},{"name":"newContract","type":"address"}],"name":"setAddress","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes4"}],"name":"config","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_id","type":"bytes4"},{"name":"_val","type":"string"}],"name":"setConfig","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes4"}],"name":"lib","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"rootNode","outputs":[{"name":"","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[{"name":"_ens","type":"address"},{"name":"_rootNode","type":"bytes32"}],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":false,"stateMutability":"nonpayable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_type","type":"bytes32"},{"indexed":false,"name":"_allowed","type":"bool"}],"name":"LogWhiteListUpdated","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_type","type":"bytes4"},{"indexed":false,"name":"newAddress","type":"address"}],"name":"LogLibUpdated","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_type","type":"bytes4"},{"indexed":false,"name":"val","type":"string"}],"name":"LogConfigUpdated","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_nodeID","type":"bytes32"}],"name":"LogAddedObject","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_nodeID","type":"bytes32"}],"name":"LogRemovedObject","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"a","type":"address"}],"name":"AddrChanged","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_newOwner","type":"address"}],"name":"LogChangeOwner","type":"event"}]
```

### USNRegistrar

The USNRegistrar is used to register subnodes in the ENS.

Source: [USNRegistrar.sol](https://github.com/slockit/usn-mvp/blob/develop/contracts/ENS/USNRegistrar.sol)

Contract: [0xdeD8b0fA9CE389Bf0E0cB74eBF40d0A390c5D537](https://kovan.etherscan.io/address/0xdeD8b0fA9CE389Bf0E0cB74eBF40d0A390c5D537)

ABI:

```javascript
[{"constant":true,"inputs":[],"name":"difficulty","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"ens","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"resolver","type":"address"}],"name":"setResolver","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_newRegistrar","type":"address"}],"name":"updateRegistrar","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"val","type":"uint256"}],"name":"setDifficulty","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_subnode","type":"bytes32"},{"name":"_owner","type":"address"}],"name":"registerObject","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_admin","type":"address"}],"name":"setAdmin","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newOwner","type":"address"}],"name":"changeOwner","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"rootNode","outputs":[{"name":"","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[{"name":"_ens","type":"address"},{"name":"_rootNode","type":"bytes32"}],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"payable":false,"stateMutability":"nonpayable","type":"fallback"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_newOwner","type":"address"}],"name":"LogChangeOwner","type":"event"}]
```
