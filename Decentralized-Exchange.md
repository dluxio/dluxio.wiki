## DEX (Decentralized Exchange)

`steem-state` is also capable of escrow transactions and virtual operations (things implied), enabling it to directly integrate with Ethereum, EOS, and any other smart contract or API that also allows escrow and.

![dlux exchange with escrow](https://ipfs.io/ipfs/QmWJpjyYwtELhqtfEiFY7cF1XWgSfay3sAcgxJhYoVcfxv)

Alice has 10 STEEM, and wants to buy 50 DLUX (the current market price). There are no buyers yet, so Alice checks the network to see which nodes are active, and selects Charlie as an agent, and David to forward the transaction to a buyer.

Now the 10 STEEM is in escrow between Charlie and David. Bob sees the contract: 10 STEEM for 50 DLUX, and buys it. The 50 DLUX is sent to Alice, and the 10 STEEM is released from escrow to David. DLUX holds 50 DLUX of David's as collateral until David sends the 10 STEEM to Bob.

Charlie reports the transaction earning DLUX for using his STEEM Resource Credits (RC)
David reports the transaction and forwards the STEEM, using twice the Resource Credits, earning twice the DLUX

No information asymmetry either way, all transactions on the DX are open.

[Next: Encrypted Relay](https://github.com/dluxio/dluxio/wiki/Encrypted-Relay)