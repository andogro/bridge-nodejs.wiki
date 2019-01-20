## What is the POA Bridge

The POA Bridge allows users to transfer assets between two chains in the Ethereum ecosystem. Coins are locked in one network and representative tokens are minted in another. When the process is reversed, the representative tokens are burned on the network where there were minted, and the locked coins are released.

Cross-chain bridges provide the potential for scalability and connection - interoperatility - between previously siloed Ethereum networks. Please see the (FAQs)[https://poanet.zendesk.com/hc/en-us/categories/360000349273-POA-Bridge] for general information about POA Bridge usage.

   Chain and Network Definitions
   Bridge Modes

## POA Bridge Elements

The POA Bridge is comprised of several elements located in different POA Network repositories. 

* **TokenBridge**. Listens to events and sends transactions to authorize asset transfers. 
    :bridge_at_night: Repo | :green_book: Documentation
* **Bridge Smart Contracts**. Manages bridge validators, collects signatures, and confirms asset relay and disposal.
    :bridge_at_night: Repo | :green_book:Documentation
* **Bridge UI Application**. A DApp GUI to transfer tokens and coins between chains.
    :bridge_at_night: Repo | :green_book: Documentation
* **Bridge Monitor**. A tool for checking balances and unprocessed events in bridged networks.
   :bridge_at_night: Repo | :green_book: Documentation
* **Bridge Deployment Playbooks**. Manages configuration instructions for remote deployments.
    :bridge_at_night: Repo | :green_book: Documentation