## What is the POA Bridge

The POA Bridge allows users to transfer assets between two chains in the Ethereum ecosystem. Coins are locked in one network and representative tokens are minted in another. When the process is reversed, the representative tokens are burned on the network where there were minted, and the locked coins are released.

Cross-chain bridges provide the potential for scalability and connection - interoperatility - between previously siloed Ethereum networks. Please see the [FAQs](https://poanet.zendesk.com/hc/en-us/categories/360000349273-POA-Bridge) for general information about POA Bridge usage.

### General Information
*    [[Chain and Network Definitions|network-definitions]]: A bridge is created between 2 networks, referred to as a Native (or Home) Network and a Foreign network. 
*    [[Bridge Modes|bridge-modes]]: A bridge can be configured for several different network configurations. This includes a Native-to-ERC20 Bridge, an ERC20-to-ERC20 bridge, and an ERC20-to-Native Bridge.

## Bridge Components
The bridge consists of several components, including smart contracts, an event handler, and an optional UI. See the [[Bridge Components|bridge-components]] section for more information regarding each component.

The TokenBridge event handler is a NodeJS application, and the smart contracts are written in Solidity.

## Configuration
See the Getting Started section and Tutorials for information on configuration and bridge deployment.