The Bridge Smart Contracts collect bridge validator's signatures to approve and facilitate relay operations. The contracts support all bridge modes.

Each bridge requires a Home Bridge Contract, Foreign Bridge Contract, and Validators Contract (deployed on both networks). The ERC677 token contract is also deployed - in `NATIVE-TO-ERC` mode it is deployed on the Foreign network, and in `ERC-TO-ERC` it is deployed on the Home network.

A functional bridge needs an administrator, a set of validators, and users. See the bridge roles and responsibilities for more information.

## Deployment

The contracts can be deployed using either NodeJS or Docker. For an overview of the entire Bridge deployment process, see the tutorials.

