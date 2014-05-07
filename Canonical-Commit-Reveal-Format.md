The following describes a technique for precommitting to and then revealing a transaction without having to store extra data in the commit transaction.

The usual approach involves putting the hash of the true transaction into the precommit transaction, but we exploit the fact that we can inject data into the derivation process for Bitcoin-style addresses. 

This technique also allows you to nonce the transaction without adding any overhead to either transaction and in a way that can be re-created from an HD wallet which does not break if keys are generated from a branch whose master public key is known.

Let `k` be a freshly generated private key on an HD wallet branch.
Derive `k1 := D(k, H(k))`. We do this because `K1` the public key needs to be un-derivable for the following steps, and forking to a new key derivation branch protects us against a published master public key for the master key that `k` derived from. Let "tx" be the final transaction *without* the "this is my commit" 

Let

`K2 := D(K1, H(tx))`

`A2 := A(K2)`

The "commit" transaction output has *just* a `claim_by_signature` output to the `A2` address.
The "reveal" transaction is `tx` with an extra `claim_by_signature` input for `A2`.

Verify that A1 was generated using tx and K1:

`K2 := D(K1, H(tx))`

`A2 := A(K2)`

`K2` cannot be derived from any public master key because `K1`'s derivation seed was freshly generated and never published.