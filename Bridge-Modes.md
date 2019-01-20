The Bridge can be configured to support several modes.

* **Native to ERC20**: An EVM sidechain coin is converted to an ERC-20 token on the Ethereum network. When a bridge transfer is initiated from the Native side, coins are locked on the Native sidechain and minted on the Ethereum network. When bridged in the opposite direction, tokens are burned on the Foreign side and unlocked in the Native network. The POA to POA20 Bridge uses this mode.

* **ERC20 to ERC20**: ERC20 tokens are locked on the Foreign network and minted as ERC20 compatible tokens(ERC677 tokens) on the Native network. When transferred from Native to Foreign, the ERC677 tokens are burned and the ERC20 tokens unlocked. 

* **ERC20 to Native**: Coins are locked in the Foreign Network and ERC20 tokens are minted in the Native network. An example network that uses this bridge is the xDAI chain.  