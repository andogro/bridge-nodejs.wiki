The following provides an example installation of the Bridge, using the POA Sokol and Ethereum Kovan testnets. We use Docker containers to simplify the Bridge oracle deployment. This tutorial covers settings for all 3 modes of deployment.

An additional tutorial which uses Truffle to create sample smart contracts is located [here](https://beta.kauri.io/article/19072f7340184628b47c0d86e7feac6d). 

## Requirements

* Docker
* NodeJS
* NPM
* Nifty Wallet

## Example Setup

For this example we will use a single ETH address - multiple addresses will typically be used for a production setup. 

1. Prepare a temporary ETH address for deployment by creating a new wallet account. This wallet address will be used for deploying bridge contracts to both networks, as the bridge contracts management wallet, and as the validator's wallet address.  There are several ways to do this - here we use MyEtherWallet.com. 
   1. Go to MyEtherWallet.com, enter an easy to remember password, and click Create New Wallet
   2. Download the keystore file and access your wallet using this file
   3. Save the wallet address and private key in a text file.

2. Fund the test accounts.
   1. Fund the Home account using the [POA Sokol Faucet](https://faucet-sokol.herokuapp.com/)
   2. Get free Kovan Coins from the [gitter channel](https://gitter.im/kovan-testnet/faucet) or [Iracus faucet](https://github.com/kovan-testnet/faucet) for the Foreign account.

3. Create an empty folder for setting up your bridge. In this example we call it `sokol-kovan-bridge`.
`mkdir sokol-kovan-bridge && cd sokol-kovan-bridge`  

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
      6. Change limits for FOREIGN_DAILY_LIMIT, FOREIGN_MAX_AMOUNT_PER_TX and MIN_AMOUNT to 0
      7. Reduce HOME_MIN_AMOUNT_PER_TX limits to 5000000000000000
      8. Change FOREIGN_REQUIRED_BLOCK_CONFIRMATIONS to 1
      9. Add placeholder address to FOREIGN_ERC20_TOKEN_ADDRESS. use 0x followed by 40 characters, for example: 0xcafecafecafecafecafecafecafecafecafecafe
      10. Comment out or delete BLOCK_REWARD_ADDRESS
      9. Save the file.

7. Prepare the Docker container:  docker-compose up --build
   
8. Deploy a Foreign test token:  `./deploy.sh token`  Note: Accounts must be funded (step 2).

```Bash example
[Foreign] deploying ERC20 token
pending txHash 0x3fd5f3daa4c37a1dbfb1da76d33b72da22c36fc4292366dda826c79f3f232cd8
[Foreign] ERC20 Token:  0x8E50a077d06605d605945480aC46DB5f7617cAf7
[Foreign] minting 100 tokens and transfer them to  0xCB82963eF12467A3078EBDDBC60ebdf5a25cD861
pending txHash 0xcbf7cae5aa83328e5887dfb39e41c003dfcdad51b0b48a08aa6b1e45368ecbac

Token deployment is completed
```

9. Copy the [Foreign] ERC20 Token from the step above. Paste into BlockScout (be sure to select Kovan network from dropdown) to verify token creation.

10. Change .env parameters for Sokol (Home Network) deployment
    1. `vim deploy/.env`
    2. Change TOKEN_NAME to 'Demo Token in Sokol'
    3. Paste in FOREIGN_ERC20_TOKEN_ADDRESS from step 7
    4. Save

11. Deploy the contract `./deploy.sh`  <show output>

12. Under set bridge contract on ERC677BridgeToken there is a pending txHash. Copy this item and check in blockscout

    * When deployment is finished, check that the `bridgeDeploymentResults.json` file exists in the `poa-bridge-contracts/deploy` directory and includes the bridge contract addresses.  

13. Install and run the POA Token Bridge.
    * Go to the `sokol-kovan-bridge` folder and `git clone https://github.com/poanetwork/token-bridge`
    * Follow instructions in the [POA Token Bridge repo](https://github.com/poanetwork/token-bridge).

If successful, you will see bridge processes run when you issue a command. For example, run `npm run watcher:signature-request`

**Example NPM Output:**
```bash
[1539195000507] INFO (watcher-signature-request): Connected to redis
[1539195000545] INFO (watcher-signature-request): Connected to amqp Broker
[1539195006085] INFO (watcher-signature-request): Found 0 UserRequestForSignature events
[1539195011467] INFO (watcher-signature-request): Found 0 UserRequestForSignature events
```

**Example Docker Output:**

**Note:** The output will depend on your Docker configuration. You may need to access the container logs to view.

```bash
{"level":30,"time":1539366879816,"msg":"Connected to redis","validator":"0x..........","name":"watcher-signature-request","v":1}
{"level":30,"time":1539366879880,"msg":"Connected to amqp Broker","validator":"0x..........","name":"watcher-signature-request","v":1}
{"level":30,"time":1539366885587,"msg":"Found 0 UserRequestForSignature events","validator":"0x..........","name":"watcher-signature-request","v":1}
```
