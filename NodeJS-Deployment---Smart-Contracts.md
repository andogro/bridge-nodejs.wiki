You can use NODEJS or Docker to deploy the smart contracts. NodeJS deployment example is below.

## NODEJS

1. Clone Repository and CD to root folder

```
git clone https://github.com/poanetwork/poa-bridge-contracts.git && cd poa-bridge-contracts
```

2. Install Dependencies
```
npm install
```
3. Compile the source contracts
```
npm run compile
```
4. Create a .env file
```
cd deploy
cp .env.example .env
```
5. Change ENV parameters according to the bridge mode:
   * NATIVE-TO-ERC ENV Configuration Example
   * ERC-TO-ERC ENV Configuration Example
   * ERC-TO-NATIVE ENV Configuration Example
6. Ensure funds exist in the deployment accounts of both the Home and Foreign networks. This includes Ether to pay for gas costs as required.
7. Deploy the contracts
```
Run node deploy.js.
```