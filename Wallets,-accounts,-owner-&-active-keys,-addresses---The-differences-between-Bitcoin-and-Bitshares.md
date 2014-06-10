## Unfinished

### Wallets, accounts & active keys, addresses - The differences between Bitcoin and Bitshares

#### Bitcoin

Each public key has a private key, if you want to send funds you can do so by sending it to someones public key (his address).

* Each wallet can contain multiple addresses.
* Each address has a private key.

#### Bitshares

If you want to send funds to someone with Bitshares, you can do so by sending it to someones account, each account has multiple account keys which are used to generate an address to send funds to behind the scenes (stealth address). Generally only the active account key is used, but there is a history of inactive account keys in the blockchain. This allows Bitshares to come across user-friendly, as the user will never have to see a private or public key to make use of Bitshares DAC's. Account names also have the benefit of being a lot more memorable than a public key.

* Each wallet can contain multiple accounts.
* Each account has multiple keys to generate (receiving) addresses  with.
* Each account has a private key attached to it.
* Each account key has a private key attached to it, account keys work just like stealth addresses.