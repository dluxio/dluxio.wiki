## The first dlux tokens are being sold at auction in VR right now [dlux.io/ico](https://dlux.io/ico)

Or simply send STEEM to @robotolux to earn dlux Open Token

dOT allows us to reward user actions such as re-steeming our ads, sharing dlux on other social platforms, and other types of engagement. 

* Immediately incentivize participation in the dlux p2p economy
* Distribute tokens from the reward pool to token holders, based on STEEM rewards
* Incentives for any action a webserver can verify
* Decentralized exchanges with asset transfer
* Issue SMT tokens from our auction pool daily

> **New tokens added to the reward pool can be earned by token holders for dlux content based on beneficiary rewards.**

## dlux Open Token ([GitHub Source](https://github.com/dluxio/dlux_open_token))
The initial dlux token is built using `steem-state`, and dlux maintains a node to generate the reward pool.

At 5% APY inflation, every 100 STEEM blocks produce 47.5 dlux, which is added to the reward pool.

The reward pool is used to incentivize others to run `steem-state` nodes to verify integrity and that we're running our code fairly and correctly, provable through the hash. The 20 fastest verification responses earn rewards.

All witness `steem-state` nodes save the most current 100 STEEM blocks to local storage. Every 100 blocks, a state file is posted to IPFS. The hash generated is broadcast in an announcement transaction, linking to the state file. Any witness can validate the dlux node and audit the state.

### `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))

Our `steem-state` node currently runs on a free Heroku dyno, and anyone else is welcome to build one as well!

```javascript
code goes here
```

[Next: Open Markets](https://github.com/dluxio/dluxio/wiki/Open-Markets)