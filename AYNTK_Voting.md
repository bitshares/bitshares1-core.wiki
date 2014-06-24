_This series of articles/posts is intended to be an extensible work considering
parts of DPOS/BitShares technically. If you feel something is missing just tell
me and I will add it._
_The goal is to have an article we can use to construct a FAQ for a technical
description of the ecosystem._


***
This article is outdated as of most recent switch to "Approval voting". Stay tuned!
https://bitsharestalk.org/index.php?topic=5164.msg67657#msg67657
https://bitsharestalk.org/index.php?topic=5205.0
***



# All about Voting in DPOS

##What is a delegate?
* A delegate (101 delegates currently exist in BitShares XT-test) is an authority that is allowed to produce and broadcast blocks.
* Producing a block consists of collecting transactions of the P2P network and signing it with the delegate's private key.
* In each round, all 101 delegates need to build one and only one block.
* Your delegate's (if you run one) spot in the round is assigned randomly at the end of the previous block

##How do I become a delegate?
* You need to register a name in the blockchain with the 'delegate'-flag set: i.e. (see the 'true)
`wallet_account_register <account_name> <pay_from_account> {} true`
* If you already own a registered name you can update your account to be a delegate via:
`wallet_account_update_registration <account_name> <pay_from_account> {} true`
* Registering as a delegate is not for free, it comes with a fee of (currently) around 10 XTS and will be payed by the account _<pay_from_account>_

##Why am I not producing any blocks?
* Several issue might be the cause:
  * You do not have your machine synchronized with the network: (time, latest block)
  * You do not have enough votes to be nominated as block-producing delegate
If you run: `blockchain_list_delegates 1 200` you will see the 200 registered delegates with the most votes. If your delegate is among the first 101, you are allowed to produce blocks. If not, you need to collect new votes for your delegate.
  * You have not enabled block production in your wallet (see wallet_enable_delegate_block_production command)

##How do I get 'votes'?
* You need to persuade others to give trust to your delegate by running: `wallet_set_delegate_trust_level <delegate_name> [trust_level]` (trust_level > 0)
* Whenever an other user gives trust to your delegate **and** transfers (parts of) his stake that particular stake **may** vote in favor for your delegate.
* If a user trusts more than one delegate, the wallet selects a delegate to which the stake votes for.
* You can take a look at which delegates your stakes vote for by running: `wallet_list_unspent_balances`

##What is trust in the wallet?
* The 'trust' given in the wallet is a feature to simplify voting and making it easy for non-techs to participate
* The max amount of stake that can vote for a delegate is 1% of all XTS. A transaction which raises the stake voting for any particular delegate to more than 1% is invalid.
* Thus, the wallet determines (by optimization of several criteria) which trusted delegate gets the vote

##How are 'votes' counted?
* If a transaction sends N XTS and votes for a given delegate, that delegate receives N votes

##Is there an anti-vote?
* Yes there is. You can set the an anti-trust by running:  `wallet_set_delegate_trust_level <delegate_name> [trust_level]` (trust_level **<** 0)

##Sources:
 * http://bitshares.org/documentation/group__dpos.html
 * https://bitsharestalk.org/index.php?topic=4984.0
 * https://bitsharestalk.org/index.php?topic=4927.0
 * https://bitsharestalk.org/index.php?topic=4869.0
 * https://bitsharestalk.org/index.php?topic=4853.0
 * https://bitsharestalk.org/index.php?topic=4836.0
 * https://bitsharestalk.org/index.php?topic=4714.0