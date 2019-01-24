The following provides an example installation of an ERC20-ERC20 bridge, using the POA Sokol and Ethereum Kovan testnets. We use Docker containers to simplify TokenBridge deployment. 

An additional tutorial which uses Truffle to create sample smart contracts is located [here](https://beta.kauri.io/article/19072f7340184628b47c0d86e7feac6d). **Note:** the truffle tutorial uses previous versions of the contracts.

## Repositories

* Bridge Smart Contracts: https://github.com/poanetwork/poa-bridge-contracts  
  [Release: 1.2](https://github.com/poanetwork/poa-bridge-contracts/releases/tag/1.2)

* TokenBridge: https://github.com/poanetwork/token-bridge.git  
  [Release: 1.1.0](https://github.com/poanetwork/token-bridge/releases/tag/1.1.0)

* Bridge UI: https://github.com/poanetwork/bridge-ui.git  
  [Release: 2.0.0](https://github.com/poanetwork/bridge-ui/releases/tag/2.0.0)

## Requirements

* Docker
* NodeJS
* NPM
* Nifty Wallet

## Example

### Setup

For this example we will use a single ETH address - multiple addresses will typically be used for a production setup. 

1. Prepare a temporary ETH address for deployment by creating a new wallet account. This wallet address will be used for deploying bridge contracts to both networks, as the bridge contracts management wallet, and as the validator's wallet address.  There are several ways to do this - here we use MyEtherWallet.com. 
   1. Go to [MyEtherWallet.com](http://www.myetherwallet.com), enter an easy to remember password, and click Create New Wallet
   2. Download the keystore file and access your wallet using this file
   3. Save the wallet address and private key in a text file.

2. Fund the test accounts.
   1. Fund the Home account using the [POA Sokol Faucet](https://faucet-sokol.herokuapp.com/)
   2. Get free Kovan Coins from the [gitter channel](https://gitter.im/kovan-testnet/faucet) or [Iracus faucet](https://github.com/kovan-testnet/faucet) for the Foreign account.

3. Create an empty folder for setting up your bridge. In this example we call it `sokol-kovan-bridge`.
`mkdir sokol-kovan-bridge && cd sokol-kovan-bridge`  

### Smart Contracts

4. Clone contracts repository. `git clone https://github.com/poanetwork/poa-bridge-contracts && cd poa-bridge-contracts`

5. Copy the example deploy.env file `cp deploy/.env.example deploy/.env`

6. Set deployment parameters in the new file `vim deploy/.env`
   1. **ERC20 - ERC20**
      1. Use `BRIDGE_MODE=ERC_TO_ERC`, comment out or delete other modes
      2. Add `DEPLOYMENT_ACCOUNT_PRIVATE_KEY` from text file
      3. Add a name for `BRIDGEABLE_TOKEN_NAME` and `BRIDGEABLE_TOKEN_SYMBOL`
      4. Change urls - for this example keep `HOME_RPC_URL` as sokol and change `FOREIGN_RPC_URL` to kovan.infura.io
      5. Copy address from text file and add to Home and Foreign parameters: 
         * `HOME_OWNER_MULTISIG`
         * `HOME_UPGRADEABLE_ADMIN_VALIDATORS`
         * `HOME_UPGRADEABLE_ADMIN_BRIDGE`
         * `FOREIGN_OWNER_MULTISIG`
         * `FOREIGN_UPGRADEABLE_ADMIN_VALIDATORS`
         * `FOREIGN_UPGRADEABLE_ADMIN_BRIDGE`
         * `VALIDATORS`
      7. Reduce FOREIGN & HOME_MIN_AMOUNT_PER_TX limits to 5000000000000000
      8. Change FOREIGN_REQUIRED_BLOCK_CONFIRMATIONS to 1 (to increase speed)
      9. Add placeholder address to FOREIGN_ERC20_TOKEN_ADDRESS. use 0x followed by 40 characters, for example: 0xcafecafecafecafecafecafecafecafecafecafe
      10. Comment out or delete BLOCK_REWARD_ADDRESS
      9. Save the file.

7. Prepare the Docker container:  docker-compose up --build
   
8. Deploy a Foreign test token:  `./deploy.sh token`  Note: Accounts must be funded (step 2).

```Bash example
[Foreign] deploying ERC20 token
pending txHash 0x...
[Foreign] ERC20 Token:  0x...
[Foreign] minting 100 tokens and transfer them to  0x...
pending txHash 0x....

Token deployment is completed
```

9. Copy the newly created [Foreign] ERC20 Token from step 8. Paste into BlockScout (be sure to select Kovan network from dropdown) to verify token creation.

10. Change .env parameters for Sokol (Home Network) deployment
    1. `vim deploy/.env`
    2. Change TOKEN_NAME to 'Demo Token in Sokol'
    3. Paste in FOREIGN_ERC20_TOKEN_ADDRESS from step 7
    4. Save

11. Deploy the contract `./deploy.sh`. When contracts are deployed successfully, you will see the output.
```
Deployment has been completed.

[   Home  ] HomeBridge: 0x... at block <block number>
[   Home  ] ERC677 Bridgeable Token: 0x....
[ Foreign ] ForeignBridge: 0x.... at block <block number>
[ Foreign ] ERC20 Token: 0x....
Contracts Deployment have been saved to `bridgeDeploymentResults.json`
{
    "homeBridge": {
        "address": "0x...",
        "deployedBlockNumber": <block_number>,
        "erc677": {
            "address": "0x..."
        }
    },
    "foreignBridge": {
        "address": "0x...",
        "deployedBlockNumber": <block number>
    }
}
```
12. Copy the JSON output and paste into a text file.

### TOKEN BRIDGE 

13. Install and run the POA Token Bridge. Go to the `sokol-kovan-bridge` folder and `git clone https://github.com/poanetwork/token-bridge && cd token-bridge`

14. Copy .env.example file `cp .env.example .env`

15. Update variables in .env according to JSON output in step 12:
**ERC20_to_ERC20**
* HOME_RPC_URL
* FOREIGN_RPC_URL
* HOME_BRIDGE_ADDRESS
* FOREIGN_BRIDGE_ADDRESS
* ERC20_TOKEN_ADDRESS
* VALIDATOR_ADDRESS_PRIVATE_KEY
* HOME_START_BLOCK
* FOREIGN_START_BLOCK

16. Use Docker to start Bridge Processes:

**Initial Build & Run:**
`VALIDATOR_ADDRESS=<validator address> VALIDATOR_ADDRESS_PRIVATE_KEY=<validator address private key> docker-compose up -d --build`

**Subsequent Runs:** 
`VALIDATOR_ADDRESS=<validator address> VALIDATOR_ADDRESS_PRIVATE_KEY=<validator address private key> docker-compose up --detach`

**Note**: To access the output, view the Docker logs:
* Find the container name: `docker-compose images`
* [View the logs](https://docs.docker.com/v17.09/edge/engine/reference/commandline/container_logs/#description) : `docker container logs [OPTIONS]CONTAINER`


### BRIDGE UI

17. Return to the `sokol-kovan-bridge` folder and `git clone https://github.com/poanetwork/bridge-ui.git && cd bridge-ui`

18. Update submodules `git submodule update --init --recursive --remote`

19. Install dependencies `npm install`

20. Create a .env file from the example file `cp .env.example .env`

21. Insert appropriate addresses and networks from previous installation steps. Other parameters do not need to change for this tutorial, but can be viewed in the [bridge-ui repo](https://github.com/poanetwork/bridge-ui.git). Save the file.
 ```bash
    # HomeBridge address:
    REACT_APP_HOME_BRIDGE_ADDRESS=0x.. 
    # ForeignBridge address:
    REACT_APP_FOREIGN_BRIDGE_ADDRESS=0x..
    # https public RPC node for Foreign network
    REACT_APP_FOREIGN_HTTP_PARITY_URL=https://kovan.infura.io
    # public RPC node for Home network 
    REACT_APP_HOME_HTTP_PARITY_URL=https://sokol.poa.network 
```

22. Build the UI `npm run start`

23. To transfer tokens, login to a web3 wallet like Nifty Wallet and ensure it is funded for both sides of the bridge.



