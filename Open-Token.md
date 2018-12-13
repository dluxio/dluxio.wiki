The first dlux tokens are released on STEEM and allow us to reward user actions such as resteeming our ads, sharing dlux on other social platforms, and other types of engagement.

This immediately allows us to start incentivizing participation in the dlux p2p economy! We can distribute tokens from the reward pool to token holders, based on steem rewards. We can provide incentives for any action a webserver can verify. We can set up decentralized exchanges and allow asset transfer today. As well as issue SMT tokens from our auction pool daily.

dlux smart tokens will issue new tokens from the interest pool to dlux content based on benificary rewards. must be a token holder to participate

dlux dApps include a sophisticated cryptographic wallet packing serious functionality.

## Integrated Wallet
Our wallet handles `STEEM` assets, as well as `steem-state` assets like `dlux Open Token` and `Steem Monsters`

### Unified Asset View
See all your assets in one place:
* Crypto Assets
* Non Fungible Tokens
* Smart Contracts

Authenticated users can perform:
* Asset Transfers
* Escrow Transactions
* Voting
* Delegation

### Send API
```javascript
code here
```
### Balance Inquiry API
```javascript
code here
```
## dlux Open Token ([GitHub Source](https://github.com/dluxio/dlux_open_token))

Each 100 STEEM blocks get saved to local storage then posts a state file to IPFS which generates a hash for an announcement transaction linking to the latest `steem-state`, blocks produce 47.5 dlux through inflation that go into the reward pool. Inflates at 5% APY

The reward pool will incentivize people to run `steem-state` nodes to verify integrity and that we're running our code correctly and fairly provable through the hash. The 20 fastest verification responses earn rewards.

## dlux Open Markets

Others are encouraged to provide services and bid the cost down, just like on AWS (Amazon Web Services).

Here is a data structure for our IPFS pinning service:
```javascript
stats: {
    hashLastIBlock: '',
    tokensSupply: 100000000000,
    interestsRate: 5000,
    nodeRate: 10000,
    IPFSRate: 20000,
    relayRate: 10000,
    contributorRate: 20000,
    savingsRate: 10000,
    marketingRate: 20000,
    contentRate: 10000,
    currationRate: 25000
  },
  markets: {
    node: {
      'dlux-io': {
        domain: 'https://dlux-token.herokuapp.com',
        blocksBehind: 0,
        bidRate: 10000
      }
    },
    ipfs: {
      'dlux-io': {
        domain: 'https://ipfs.dlux.io',
        alive: 0,
        bidRate: 20000,
        kbStored: 0
      }
    },
    relay: {
      'dlux-io': {
        domain: 'https://chat.dlux.io',
        alive: 1,
        bidRate: 10000
      }
    },
    contributors: {
      'disregardfiat': {
        bidRate: 0
      },
      'markegiles': {
        bidRate: 0
      }
    }
  }
}
```
### How it works
All participating witness nodes bid, and the lowest 20 bids are averaged to determine the price. Reward tokens are paid out equally. The program verifies your service is online, and tokens are distributed from the rewards pool per kb stored.

1. Call `dlux-token` for stats
2. `dlux-token` returns the preferred IPFS nodes you can upload to
3. Upload event happens, program records kbs data transfer
4. kb/reward amount paid out from rewards pool
## DEX (Decentralized Exchange)

`steem-state` is also capable of escrow transactions and virtual operations (things implied), enabling it to directly integrate with Ethereum, EOS, and any other smart contract or API that also allows escrow and.

## `steem-state` ([GitHub Source](https://github.com/nicholas-2/steem-state))
dlux Smart Tokens are built with `steem-state`

Our `steem-state` node currently runs on a free Heroku dyno, and anyone else is welcome to as well!

[Next: Encrypted Relay](https://github.com/dluxio/dluxio/wiki/Encrypted-Relay)