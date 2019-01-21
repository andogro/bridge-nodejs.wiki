The deployment setup will vary based on the type of bridge you are deploying.  [[Tutorials|tutorials]] for each bridge mode detail the associated processes. Assuming networks are configured and running, you will:

* Configure and deploy the [[POA Bridge Smart Contracts|Bridge-Smart-Contracts]].

* Deploy the [[TokenBridge|TokenBridge]] to watch events and process transfer calls. [[Deployment Playbooks|bridge-deployment-playbooks]] can automate some of these processes.

* Deploy the optional [[Bridge UI|bridge-ui-application]].

* Configure and launch the [[bridge monitor|bridge-monitor]].

Detailed instructions for configuring and launching each component are located in their section.

## Requirements:

The tutorial examples use Docker and NodeJS. This is the recommended toolset, although it is possible to configure and deploy only using NodeJS and NPM.

* NodeJS
* Docker (optional but recommended)
* Nifty Wallet or Metamask






