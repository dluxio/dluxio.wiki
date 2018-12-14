The dlux side chain is comprised of State, Relay, and IPFS nodes. Together, the nodes are able to verify things off chain to reach deterministic soft consensus on state.

**State Nodes:** Record state of IPFS, Relay, and State nodes to reach consensus about the state of dlux infrastructure and token economy using `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))

**Relay Nodes:** Turn servers offering real-time authentication for live-streaming, gaming, chatrooms, and avatars using `d-connect` ([Glitch Source](https://glitch.com/edit/#!/dconnect))

**IPFS Nodes:** File hosting services that pin IPFS assets to storage

### Oracle Node Framework
1. State Nodes maintain state in RAM
2. Every 100 blocks, a state file is posted to IPFS
3. Each node then queries the API of each node and broadcasts agreements so a deterministic state can be calculated
4. off-chain services now have deterministic consensus that can be rewarded via PoB.

Finally we have a way to verify something is done off chain. This means we can incentivize people to build decentralized infrastructure.

Arrive at a consensus of real world things in a deterministic way on blockchain.

Each STEEM account can run one IPFS Node, one State Node, and one Relay Node.

Put up relay with domain name and bidrate
```json
dlux_token_relay_add {
domain: 'https://token.dlux.io',
bidRate: 10000
}
```
### Decentralized Mesh Network
Each node queries every other node to make sure there is consensus to verify the non-reversible block every 100 blocks that issues block rewards, which are determined by the bid rate (cost of running a node) determined by the users running nodes, and the users querying 

All nodes are ranked on their performance: including latency, demand, accuracy, uptime, and usage.

An average of the top 20 nodes in each category sets the bid rate (price per unity). 

The hash is deterministic and already agreed on, the outcome is easy to know, because the if statement is known.

[Next: Decentralized Exchange](https://github.com/dluxio/dluxio/wiki/Decentralized-Exchange) 