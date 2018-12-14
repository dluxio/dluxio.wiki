By running a State Oracle, you join a mesh network of nodes forming a side-chain to the STEEM blockchain.

State Oracles are nodes running `steem-state` to collectively determine the state of dlux token.

### `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))
All witness `steem-state` nodes save the most current 100 STEEM blocks to local storage. Every 100 blocks, a state file is posted to IPFS. The hash generated is broadcast in an announcement transaction, linking to the state file. Any witness can validate the dlux node and audit the state.

Our `steem-state` node currently runs on a free Heroku dyno, and anyone else is welcome to build one as well!

```javascript
code goes here
```
### Oracle Framework for Nodes
Finally we have a way to verify something is done off chain. This means we can incentivize people to build decentralized infrastructure.

Arrive at a consensus of real world things in a deterministic way on blockchain.
Account can run IPFS Node, Steem-State node, and relay node
Put up relay with domain name and bidrate
```javascript
dlux_token_relay_add {
domain=chat.dlux.io
bidrate=10000
}
```
Steem state is storing the state of all 

relay nodes are turn servers that can handle real time traffic authentication, like twitch, and video games

All nodes are ranked on their latency, and performance


There is no good way to verify something is done. That is why Proof of Work (PoW) and Proof of Stake (PoS) exist, to skirt the problem.

The internals of a dice game

 some integer x hash = 6

The hash is deterministic and already agreed on, the outcome is easy to know, because the if statement is known.

Each node queries every other node to make sure there is consensus to verify the non-reversible block every 100 blocks that issues block rewards, which are determined by the bid rate (cost of running a node) determined by the users running nodes, and the users querying 