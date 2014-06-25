_This series of articles/posts is intended to be an extensible work considering
parts of DPOS/BitShares technically. If you feel something is missing just tell
me and I will add it._
_The goal is to have an article we can use to construct a FAQ for a technical
description of the ecosystem._

# All about Voting in DPOS

##What is a delegate?
* A delegate (101 delegates currently exist in BitShares XT-test) is an authority that is allowed to produce and broadcast blocks.
* Producing a block consists of collecting transactions of the P2P network and signing it with the delegate's private key.
* In each round, all 101 delegates need to build one and only one block.
* Your delegate's (if you run one) spot in the round is assigned randomly at the end of the previous block

##How do I become a delegate?
* You need to register a name in the blockchain with the 'delegate'-flag set: i.e. (see the 'true)
`wallet_account_register <account_name> <pay_from_account> {} true <delegate_pay_rate>`
  Where, the <account_name> referes to the account name you want to register as a
  delegate, <pay_from_account> is used to pay the registration fee, {} is an
  optional json-encoded field for arbitrary information. The parameter "true"
  enables your regestration for delegation and the <delegate_pay_rate> gives an
  option to trade between 'take all fees' (100) and 'destroy all fees' (0).
* If you already own a registered name you can update your account to be a delegate via:
`wallet_account_update_registration <account_name> <pay_from_account> {} true`
* Registering as a delegate is not for free, it comes with a fee of (currently)
  around 10 XTS and will be payed by the account _<pay_from_account>_

##Why am I not producing any blocks?
* Several issue might be the cause:
  * You do not have your machine synchronized with the network: (time, latest block)
  * You do not have enough votes to be nominated as block-producing delegate
If you run: `blockchain_list_delegates` you will see the 200 registered delegates with the most votes. If your delegate is among the first 101, you are allowed to produce blocks. If not, you need to collect new votes for your delegate.
  * You have not enabled block production in your wallet (see wallet_enable_delegate_block_production command)

##How do I get 'votes'?
* You need to persuade others to give upvotes to your delegate by running: `wallet_set_delegate_trust_level <delegate_name> 1`
* Whenever an other user gives an upvote to your (and possibly other) delegates **and** transfers (parts of) his stake that particular stake votes in favor of your delegate.
* A user can give an uvote for more than one delegate. As a result all upvoted delegates get a vote after a transaction according to the stake in that transaction.

##Why use only upvotes?
* Giving only upvotes is called **Approval Voting** and comes with several
  advantages over the old *delegation* voting.
* Currently each share can vote for a max of 1/3 of all delegates.

### Advantages
* No downvotes are needed which not only simplyfies usability but also reduces
  code and complexity.
* The wallet can construct slates (a particular selection of 101 or less delegates) and
  votes for your slate in each transaction. Existing slates can be shared among
  other users and the wallet can identify and randomly select one of these
  slates.
* The chain can have a compromise between privacy (generating a unique slate
  every time) and efficiency (reusing existing slates). 
* A NULL slate is used whenever the user does not upvote delegates
* don't have to play _whack-a-mole_ with bad delegates. [emski's attack](https://bitsharestalk.org/index.php?topic=5164.msg67657#msg67657)

### Disadvantages
* To vote for 101 delegates would require an extra 202 bytes per transaction,
  which doubles the transaction size assuming there are less than 30K total
  delegate candidates. However the blockchain applies pruning and consists only
  of the transactions of 365 days (1 year)
* A potential cost is the rate at which bad actors can be removed.
* It is harder to get minority representation in delegates

##How are 'votes' counted?
* If a transaction sends N XTS and votes to a given slate (set) of delegate, all delegates receives N votes!

##Is there an anti-vote?
* Not any more. After discovering [emski's
  attack](https://bitsharestalk.org/index.php?topic=5164.msg67657#msg67657) the
  developers decided to move over and apply **Approval Voting**

### Sources:
 * https://bitsharestalk.org/index.php?topic=5164.msg67657#msg67657
 * https://bitsharestalk.org/index.php?topic=5205.0
 * http://bitshares.org/documentation/group__dpos.html

### About the previous voting system
 * https://bitsharestalk.org/index.php?topic=4984.0
 * https://bitsharestalk.org/index.php?topic=4927.0
 * https://bitsharestalk.org/index.php?topic=4869.0
 * https://bitsharestalk.org/index.php?topic=4853.0
 * https://bitsharestalk.org/index.php?topic=4836.0
 * https://bitsharestalk.org/index.php?topic=4714.0
