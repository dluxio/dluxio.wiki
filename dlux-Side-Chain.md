The dlux side chain is comprised of several nodes running the same token software that determine their state from only signed transactions on the steem blockchain. Togethether these nodes communicate through steem and perform complex tasks. Forming a distributed trusted third party for open ended transactions, multiparty contracts, and multi step processes. These node will arrive at consensus and maintain sharding information for each node.

### Oracle Node Framework
1. State Nodes maintain state in RAM
2. Every 100 blocks, a state file is posted to IPFS
3. Each node then queries the API of each node to see what file was posted and broadcasts agreements so a deterministic state can be calculated using the blockchain as a gossip protocol.
4. off-chain services now have deterministic consensus that can be rewarded via PoB.

Finally we have a way to verify something is done off chain. This means we can incentivize people to build decentralized infrastructure.

Arrive at a consensus of real world things in a deterministic way on blockchain.

Each STEEM account can run one IPFS Node, one State Node, and one Relay Node.


### Decentralized Mesh Network
Each node queries every other node to make sure there is consensus to verify the non-reversible block every 100 blocks that issues block rewards, which are determined by the bid rate (cost of running a node) determined by the users running nodes, and the users querying 

All nodes are ranked on their performance: including latency, demand, accuracy, uptime, and usage.

An average of the top 20 nodes in each category sets the bid rate (price per unity). 

The hash is deterministic and already agreed on, the outcome is easy to know, because the if statement is known.


Welcome to the dlux_open_token wiki!
Configuration:
env vars:

    posting posting key
    active active key Can perform escrow transactions for rewards
    ACCOUNT steem account ie dlux-io
    DOMAIN Public / ie https://token.dlux.io
    BIDRATE If elected a runner, used to determine node payouts
    STARTING Hash from a recent block. Find one at https://token.dlux.io

API:
Read:

    /@username -> DLUX balance and Powered Balance
    /stats -> Current Info
    /state -> State dump, for testing
    /runners -> Who is trusted to process blocks
    /markets -> DEX Info, in progress(80%)
    /dex -> DEX Info, in progress(80%)

Write: CURRENTLY dlux_test_ prefix!!!
Custom JSON:

    send | to (account to not checked) & amount (integer, no float)
    power_up | amount (dlux to power up for voting)
    power_down | amount to schedule for power down 1
    vote_content | author permlink weight(1-10000)
    node_add | domain(https://token.example.com) bidRate(1-1000) marketingRate(1-2000}
    node_delete
    set_delegation_reward | @dlux-io to set delegation reward rate (0-2000)
    expire_post | @dlux-io to expire resteem rewards for specified post permlink
    set_resteem_reward | @dlux-io to set resteem reward rate (0-10000)

Operations

    Setting bennifactor rewards to @dlux-io >= 10% to make post votable 1
    Transfers to @robotolux automatically distributes ICO auction
    Delegations to @dlux-io paid daily and tracked automaticly
    Votes tallied and paid after ~10 days

DEX

Documentation and testing in progress(80%)
NFT / Smart Contracts

Documentation and integration in progress(50%)

[Next: Decentralized Exchange](https://github.com/dluxio/dluxio/wiki/Decentralized-Exchange) 