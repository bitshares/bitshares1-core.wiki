In a DPOS blockchain, your stake-vote is cast whenever you make a transaction. The client will select which delegate to cast the vote for based on the trust level you set in your wallet.

At the moment, there are three trust levels: distrusted, neutral, and trusted.
These can be set with arguments -1, 0, and 1, respectively

    >>> wallet_set_trust_level honest-username 1
