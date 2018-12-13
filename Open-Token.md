The first dlux tokens are released on STEEM utilizing `steem-state`

They allow us to reward user actions such as re-steeming our ads, sharing dlux on other social platforms, and other types of engagement. This immediately allows us to start incentivizing participation in the dlux p2p economy!

We can distribute tokens from the reward pool to token holders, based on steem rewards. We can provide incentives for any action a webserver can verify. We can set up decentralized exchanges and allow asset transfer today. As well as issue SMT tokens from our auction pool daily.

dlux Open Tokens will issue new tokens from the interest pool to dlux content based on benificary rewards. Must be a token holder to participate!

## dlux Open Token ([GitHub Source](https://github.com/dluxio/dlux_open_token))
Witness `steem-state` nodes save the most current 100 STEEM blocks to local storage. Every 100 blocks, a state file is posted to IPFS. The hash generated is broadcast in an announcement transaction, linking to the state file.

At 5% APY inflation, each 100 blocks produce 47.5 dlux, which is added to the reward pool.

The reward pool will be used to incentivize others to run `steem-state` nodes to verify integrity and that we're running our code fairly and correctly, provable through the hash. The 20 fastest verification responses earn rewards.

## `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))
dlux Smart Tokens are built with `steem-state`

Our `steem-state` node currently runs on a free Heroku dyno, and anyone else is welcome to build one as well!

[Next: Open Markets](https://github.com/dluxio/dluxio/wiki/Open-Markets)