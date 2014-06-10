In a DPOS blockchain, your stake-vote is cast whenever you make a transaction. The client will select which delegate to cast the vote for based on the trust level you set in your wallet.

At the moment, there are three trust levels: distrusted (-1), neutral(0), and trusted(1).


Example:

`wallet_set_trust_level honest-username 1`

#### Command explanation

#####`wallet_set_delegate_trust_level <delegate_name> <trust_level>`

#####`delegate_name`

* Input: account_name
* Explanation: The account name of the delegate you want to select the trust level for.

#####`trust_level`
* Input: -1, 0, 1
* Explanation: -1 is distrusted, 0 is neutral and 1 is trusted.