The dlux side chain is comprised of State, Relay, and IPFS, and nodes. Every 100 blocks,

### `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))
All witness `steem-state` nodes save the most current 100 STEEM blocks to local storage. Every 100 blocks, a state file is posted to IPFS. The hash generated is broadcast in an announcement transaction, linking to the state file. Any witness can validate the dlux node and audit the state.

[Next: Decentralized Exchange](https://github.com/dluxio/dluxio/wiki/Decentralized-Exchange) 