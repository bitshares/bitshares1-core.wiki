## Unfinished

### Wallets, accounts & active keys, addresses - The differences between Bitcoin and Bitshares

#### Bitcoin

In Bitcoin, each wallet has multiple accounts, which are simply groups of public keys. Accounts are purely client-side and are for accounting purposes, most users never see the notion of an "account"

A public key can be used to generate an address.

So from the user's perspective, they have a wallet with a bunch of addresses.

#### Bitshares

A BitShares wallet can have multiple accounts.

Each account has:
   * An owner key (master keypair)
   * A history of active keys, with one current active key (also called an "account key").

Each public key is used as a "stealth address". Transactions are sent to and from accounts, which use the account to generate bitcoin-style addresses behind the scenes. These are not linkable to the account keys except by the sender and the receiver.

Each account can be "registered" or "unregistered". "Registered" means that the account and its public key are stored in the blockchain for everyone to see. Registered accounts are non-transferrable and their name cannot be changed. The owner key can be used to change the active key.

The client will prevent any action where the user's intent is ambiguous because of name collisions between registered and locally unregistered accounts.

This design has two major benefits:

* The user no longer has to deal with unwieldy addresses. Transferring funds now works much like a bank transfer, where you specify a "to" and "from" name.
* Anonymity is greatly improved, as no addresses are ever reused and publicly posted account keys are never linked to particular transactions.


BitShares supports standard bitcoin-style transactions pay-to-address transactions as well, but this would only be used by advanced users with very specific use cases.