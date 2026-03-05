# Create2 Script

This project contains a script to compute the `initCodeHash` and the `getAddress` for a smart contract using the CREATE2 opcode in Ethereum.

## Usage

1. **initCodeHash**: This is the hash of the contract's initialization code. It is used as part of the CREATE2 address derivation formula.
2. **getAddress**: This is the address derived using the CREATE2 opcode, based on the `initCodeHash`, a salt, and the deployer's address.

Refer to the `create2.js` file for implementation details.
