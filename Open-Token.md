# The first dlux tokens are being sold at auction in VR right now [dlux.io/ico](https://dlux.io/ico)

dlux tokens allow us to reward user actions like re-steeming our ads, sharing dlux on other social platforms, and other types of engagement. 

* Incentivize to participate in the dlux p2p economy
* Distribute tokens from the reward pool to token holders, based on STEEM rewards
* Incentives for any action a webserver can verify
* Decentralized exchanges with asset transfer
* Issue tokens from our auction pool daily

> **New tokens added to the reward pool can be earned by token holders for dlux content based on beneficiary rewards.**

## dlux Open Token ([GitHub Source](https://github.com/dluxio/dlux_open_token))
Want dlux tokens? send STEEM to @robotolux

* The first dlux token is built using `steem-state`
* dlux maintains a `steem-state` node to generate the reward pool
* the reward pool pays for the node and incentivizes other nodes
* the more nodes, the stronger the network gets

### At 5% APY inflation, every 100 STEEM blocks adds 47.5 dlux to the pool

The reward pool is used to incentivize others to run `steem-state` nodes to verify integrity and that we're running our code fairly and correctly, provable through the hash. The 20 fastest verification responses earn rewards.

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
[Next: Open Markets](https://github.com/dluxio/dluxio/wiki/Open-Markets)