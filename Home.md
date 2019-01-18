The POA Bridge allows users to transfer assets between two chains in the Ethereum ecosystem. It is composed of several elements which are located in different POA Network repositories:

## Bridge Elements

* TokenBridge. A NodeJS oracle responsible for listening to events and sending transactions to authorize asset transfers.
* POA Bridge Smart Contracts. Used to manage bridge validators, collect signatures, and confirm asset relay and disposal.
* Bridge UI Application. A DApp GUI to transfer tokens and coins between chains.
* Bridge Monitor. A tool for checking balances and unprocessed events in bridged networks.
* Bridge Deployment Playbooks. Manages configuration instructions for remote deployments.

## Interoperability

Interoperability is the ability to share resources between networks. The POA Bridge is an interoperability protocol where users can transfer value (ERC20 compatible tokens and network coins) between chains in the Ethereum ecosystem.  This creates opportunities to use different chains for different purposes. For example, smart contracts can allocate resource intensive operations to a sidechain where transactions are fast and inexpensive.

## Network Definitions
Bridging occurs between two networks.

Home - or Native - is a network with fast and inexpensive operations. All bridge operations to collect validator confirmations are performed on this side of the bridge.

Foreign can be any chain, but generally refers to the Ethereum mainnet.