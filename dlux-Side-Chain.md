The dlux side chain is comprised of State, Relay, and IPFS nodes.

### Oracle Node Framework
The State Nodes save the most current 100 STEEM blocks to local storage. Every 100 blocks, a state file is posted to IPFS. The hash generated is broadcast in an announcement transaction, linking to the state file. Any witness can validate the dlux node and audit the state.

Each node queries every other node to make sure there is consensus to verify the non-reversible block every 100 blocks that issues block rewards, which are determined by the bid rate (cost of running a node) determined by the users running nodes, and the users querying 


All nodes are ranked on their performance: including latency, demand, accuracy, uptime, and usage.

An average of the top 20 nodes in each category sets the bid rate (price per unity). 


There is no good way to verify something is done. That is why Proof of Work (PoW) and Proof of Stake (PoS) exist, to skirt the problem.



The hash is deterministic and already agreed on, the outcome is easy to know, because the if statement is known.


### `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))
All witness `steem-state` nodes save the most current 100 STEEM blocks to local storage. Every 100 blocks, a state file is posted to IPFS. The hash generated is broadcast in an announcement transaction, linking to the state file. Any witness can validate the dlux node and audit the state.

[Next: Decentralized Exchange](https://github.com/dluxio/dluxio/wiki/Decentralized-Exchange) 