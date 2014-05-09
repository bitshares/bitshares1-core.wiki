.p2p name auction
--- 

Domains are sold in an auction-like mechanic that is different from a normal auction in a few different ways.

The first is that if you are outbid, not only is your original bid returned, but a fraction of the difference in bid value is also paid to you. This incentivizes bidding on underpriced domains. 

The second difference is that domains that have just been sold are likely to quickly re-appear on the market, as speculators are incentivized to sell back bad bets at a loss. The end result is that fewer domains should end up in the hands of people who aren't making good use of them.


If a domain has never been bid on or is expired, anybody can start an auction with their first bid. If you own a domain, you can sell it at any time. Renewals and updates are free (cost a per-byte transaction fee).

Here are the bidding and payout rules:

Required bid:
* The initial required bid for a new name is 0. If you own a name, you can initiate an auction with any initial required bid.
* Afterward, the required bid is `previous_bid - previous_required_bid`.

Payout:
* If it is a new name, the entire initial initial bid is sent to dividends. If it is a name going up for sale, the initial bid is sent to the seller.
* Afterwards, the next bid is is split as follows:
  * `previous_bid` is returned to the winner.
  * `(current_bid - previous_bid) * 0.5` is also returned to the winner.
  * `(current_bid - previous_bid) * 0.5` is sent to dividends.


This game has the following properties:

* If you are the first person to bid on a name and you actually want to buy that name to use, you are incentivized to bid **as high as you are willing to pay**.
  * If nobody bids after you, you bought the domain for a price you said you were willing to pay.
  * If you don't win your domain, you get back your domain **plus 50% of what you originally bid**, because the difference between `your_bid` and `initial_required_bid` is always `your_bid`. 
* If you see a domain for sale that is *clearly undervalued*, you are incentivized to bid on it and earn a reward. You can control your risk to some degree by not overbidding your required bid by very much - this makes it easy for people to outbid you and put that name into a bidding war.
* If you bid speculatively and nobody outbids you, there is the **concrete lost opportunity cost** of the dividends earned from the equivalent value (now known to be overpriced) of shares.



### Two-part bidding

Bids require two transactions: a commit transaction and a reveal transaction. Bids are ordered by *commit* and each commit must reference a previous reveal. **This means a revealed transaction is not valid until the reveal-to-commit time since the *previous* reveal has passed**, since someone bidding on the same auction could commit before you but reveal after you.

A commit transaction simply contains `H(pubkey, bid, output_ref)`. `pubkey` is the same key used to generate the spending address of the commit transaction - it is revealed when the commit is claimed and can be used as a nonce that can be re-created by the HD wallet.