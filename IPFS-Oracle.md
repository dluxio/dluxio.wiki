IPFS Oracles are hosting nodes that pin assets to storage.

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

[Next: dlux API](https://github.com/dluxio/dluxio/wiki/dlux-API)