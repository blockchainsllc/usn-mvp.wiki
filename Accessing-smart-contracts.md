For the MVP all contracts are deployed on the ethereum [kovan-testnet](https://kovan.etherscan.io/). Of course once we are at the release stage they will most likely all be on the public chain.

![](https://raw.githubusercontent.com/slockit/usn-mvp/develop/images/Contracts.png)

It all starts by registering the names in the ENS-Contract:

## ENS
For more information about the ENS-System, please read [here](http://docs.ens.domains/en/latest/)

Source: [ENS.sol](https://github.com/slockit/usn-mvp/blob/develop/contracts/ENS/AbstractENS.sol)

Contract: [0xcFd852dCed8906E20308084C4d49b66E2EE1765B](https://kovan.etherscan.io/address/0xcFd852dCed8906E20308084C4d49b66E2EE1765B)

ABI: 
```javascript
[{"constant":true,"inputs":[{"name":"_node","type":"bytes32"}],"name":"resolver","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"_node","type":"bytes32"}],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_label","type":"bytes32"},{"name":"_owner","type":"address"}],"name":"setSubnodeOwner","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_ttl","type":"uint64"}],"name":"setTTL","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"_node","type":"bytes32"}],"name":"ttl","outputs":[{"name":"","type":"uint64"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_resolver","type":"address"}],"name":"setResolver","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_node","type":"bytes32"},{"name":"_owner","type":"address"}],"name":"setOwner","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":true,"name":"_label","type":"bytes32"},{"indexed":false,"name":"_owner","type":"address"}],"name":"NewOwner","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":false,"name":"_owner","type":"address"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":false,"name":"_resolver","type":"address"}],"name":"NewResolver","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_node","type":"bytes32"},{"indexed":false,"name":"_ttl","type":"uint64"}],"name":"NewTTL","type":"event"}]
```

Functions and Events:

* event **NewOwner** (`bytes32indexed _node`, `bytes32indexed _label`, `address _owner`)     
    Logged when the owner of a node assigns a new owner to a subnode.
* event **Transfer** (`bytes32indexed _node`, `address _owner`)     
    Logged when the owner of a node transfers ownership to a new account.
* event **NewResolver** (`bytes32indexed _node`, `address _resolver`)     
    Logged when the resolver for a node changes.
* event **NewTTL** (`bytes32indexed _node`, `uint64 _ttl`)     
    Logged when the TTL of a node changes

* function **owner** (`bytes32 _node`)     
    constant returns (`address`) 
* function **resolver** (`bytes32 _node`)     
    constant returns (`address`) 
* function **setOwner** (`bytes32 _node`, `address _owner`)     
     
* function **setResolver** (`bytes32 _node`, `address _resolver`)     
     
* function **setSubnodeOwner** (`bytes32 _node`, `bytes32 _label`, `address _owner`)     
     
* function **setTTL** (`bytes32 _node`, `uint64 _ttl`)     
     
* function **ttl** (`bytes32 _node`)     
    constant returns (`uint64`) 

