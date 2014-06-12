***
#####`bitcoin_getaccountaddress`
`bitcoin_getaccountaddress <account_name>`
##### Description: 
Returns a current bitshare address for receiving payments to this account. If <account_name> does not exist, it will be created along with an associated new address that will be returned.
#####Parameters:
`account_name`

* Description: the account's name associated with this address

* Input type: account_name

#####Aliases:
getaccountaddress


***
#####`bitcoin_getaccount`
`bitcoin_getaccount <account_address>`
##### Description: 
Returns the account associated with the given address.
#####Parameters:
`account_address`

* Description: the address of this account

* Input type: address

#####Aliases:
getaccount


***
#####`bitcoin_dumpprivkey`
`bitcoin_dumpprivkey <account_address>`
##### Description: 
Reveals the private key corresponding to <bitsharesaddress>
#####Parameters:
`account_address`

* Description: bitshares address of the private key, base58 string hash of public key

* Input type: address

#####Aliases:
dumpprivkey


***
#####`bitcoin_encryptwallet`
`bitcoin_encryptwallet <passphrase>`
##### Description: 
Encrypts the wallet with <passphrase>.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypt

* Input type: std::string

#####Aliases:
encryptwallet


***
#####`bitcoin_addnode`
`bitcoin_addnode <node> <command>`
##### Description: 
Attempts add or remove <node> from the peer list or try a connection to <node> once, see network_add_node
#####Parameters:
`node`

* Description: The node (see network_get_peer_info for nodes)

* Input type: ip_endpoint

`command`

* Description: 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once

* Input type: std::string

#####Aliases:
addnode


***
#####`bitcoin_backupwallet`
`bitcoin_backupwallet <destination>`
##### Description: 
Safely backup wallet data to destination, which can be a directory or a path with filename.
#####Parameters:
`destination`

* Description: the full path and filename of wallet file to generate

* Input type: filename

#####Aliases:
backupwallet


***
#####`bitcoin_getaddressesbyaccount`
`bitcoin_getaddressesbyaccount <account_name>`
##### Description: 
Returns the list of addresses for the given account.
#####Parameters:
`account_name`

* Description: the account's name associated with this address list

* Input type: account_name

#####Aliases:
getaddressesbyaccount


***
#####`bitcoin_getbalance`
`bitcoin_getbalance [account_name]`
##### Description: 
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account.
#####Parameters:
`account_name`

* Description: The account to list the balance of.

* Input type: receive_account_name

#####Aliases:
getbalance


***
#####`bitcoin_getblock`
`bitcoin_getblock <block_id>`
##### Description: 
eturns information about the block with the given hash.
#####Parameters:
`block_id`

* Description: the id of the block to return

* Input type: block_id_type

#####Aliases:
getblock


***
#####`bitcoin_getblockcount`
`bitcoin_getblockcount`
##### Description: 
Returns the number of blocks in the longest block chain


***
#####`bitcoin_getblockhash`
`bitcoin_getblockhash <block_number>`
##### Description: 
Returns hash of block in best-block-chain at index provided
#####Parameters:
`block_number`

* Description: index of the block

* Input type: uint32_t



***
#####`bitcoin_getconnectioncount`
`bitcoin_getconnectioncount`
##### Description: 
Returns the number of fully-established connections to other nodes


***
#####`bitcoin_getinfo`
`bitcoin_getinfo`
##### Description: 
Returns an object containing various state info.


***
#####`bitcoin_getnewaddress`
`bitcoin_getnewaddress <account_name>`
##### Description: 
Returns a new bitcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account].
#####Parameters:
`account_name`

* Description: the name you will use to refer to this receive account

* Input type: account_name

#####Aliases:
getnewaddress


***
#####`bitcoin_getreceivedbyaddress`
`bitcoin_getreceivedbyaddress <account_address>`
##### Description: 
Returns the amount received by <bitcoinaddress> in transactions. It correctly handles the case where someone has sent to the address in multiple transactions. 
#####Parameters:
`account_address`

* Description: The received address

* Input type: address

#####Aliases:
getreceivedbyaddress


***
#####`bitcoin_importprivkey`
`bitcoin_importprivkey <wif_key> [account_name] [rescan]`
##### Description: 
Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a rescan is done, looking for existing transactions, see wallet_dump_private_key.
#####Parameters:
`wif_key`

* Description: A private key in bitcoin Wallet Import Format (WIF)

* Input type: wif_private_key

`account_name`

* Description: the name of the account the key should be imported into, if null then the key must belong to an active account

* Input type: account_name

`rescan`

* Description: If true, the wallet will rescan the blockchain looking for transactions that involve this private key

* Input type: bool

#####Aliases:
importprivkey


***
#####`bitcoin_listaccounts`
`bitcoin_listaccounts`
##### Description: 
Returns Object that has account names as keys, account balances as values. TODO: balance in result type is asset
#####Aliases:
listaccounts


***
#####`bitcoin_listtransactions`
`bitcoin_listtransactions [account_name] [count] [from]`
##### Description: 
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.
#####Parameters:
`account_name`

* Description: the name of the account for which the transaction history will be returned

* Input type: account_name

`count`

* Description: the number of transactions will be returned

* Input type: size

`from`

* Description: the position of transaction will be skipped from

* Input type: size

#####Aliases:
listtransactions


***
#####`bitcoin_sendfrom`
`bitcoin_sendfrom <fromaccount> <toaddress> <amount> [comment]`
##### Description: 
TODO: <amount> is a real and is rounded to 8 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful (not in JSON object).
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`toaddress`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendfrom


***
#####`bitcoin_sendmany`
`bitcoin_sendmany <fromaccount> <to_address_amounts> [comment]`
##### Description: 
amounts are double-precision floating point numbers
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_address_amounts`

* Description: the public_key to send

* Input type: map< address, amount >

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendmany


***
#####`bitcoin_sendtoaddress`
`bitcoin_sendtoaddress <address> <amount> [comment]`
##### Description: 
<amount> is a real and is rounded to 8 decimal places. Returns the transaction ID <txid> if successful.
#####Parameters:
`address`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendtoaddress


***
#####`bitcoin_settrxfee`
`bitcoin_settrxfee <amount>`
##### Description: 
<amount> is a real and is rounded to the nearest 0.00000001.
#####Parameters:
`amount`

* Description: the amount of the fee

* Input type: amount

#####Aliases:
settrxfee


***
#####`bitcoin_signmessage`
`bitcoin_signmessage <address> <message>`
##### Description: 
Sign a message with the private key of an address.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`message`

* Description: the massage to sign

* Input type: std::string

#####Aliases:
signmessage


***
#####`bitcoin_validateaddress`
`bitcoin_validateaddress <address>`
##### Description: 
Return information about <address>.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

#####Aliases:
validatemessage


***
#####`bitcoin_verifymessage`
`bitcoin_verifymessage <address> <signature> <message>`
##### Description: 
Verify a signed message.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`signature`

* Description: the signature of the massage

* Input type: std::string

`message`

* Description: the massage signed

* Input type: std::string

#####Aliases:
verifymessage


***
#####`bitcoin_walletlock`
`bitcoin_walletlock`
##### Description: 
Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked.
#####Aliases:
walletlock


***
#####`bitcoin_walletpassphrase`
`bitcoin_walletpassphrase <passphrase> <timeout>`
##### Description: 
Stores the wallet decryption key in memory for <timeout> seconds.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase

`timeout`

* Description: the number of seconds to keep the wallet unlocked

* Input type: time_interval_in_seconds

#####Aliases:
walletpassphrase


***
#####`bitcoin_walletpassphrasechange`
`bitcoin_walletpassphrasechange <oldpassphrase> <newpassphrase>`
##### Description: 
Changes the wallet passphrase from <oldpassphrase> to <newpassphrase>
#####Parameters:
`oldpassphrase`

* Description: the old passphrase for encrypting the wallet

* Input type: passphrase

`newpassphrase`

* Description: the new passphrase for encrypting the wallet

* Input type: passphrase

#####Aliases:
walletpassphrasechange


***
#####`bitcoin_getaccountaddress`
`bitcoin_getaccountaddress <account_name>`
##### Description: 
Returns a current bitshare address for receiving payments to this account. If <account_name> does not exist, it will be created along with an associated new address that will be returned.
#####Parameters:
`account_name`

* Description: the account's name associated with this address

* Input type: account_name

#####Aliases:
getaccountaddress


***
#####`bitcoin_getaccount`
`bitcoin_getaccount <account_address>`
##### Description: 
Returns the account associated with the given address.
#####Parameters:
`account_address`

* Description: the address of this account

* Input type: address

#####Aliases:
getaccount


***
#####`bitcoin_dumpprivkey`
`bitcoin_dumpprivkey <account_address>`
##### Description: 
Reveals the private key corresponding to <bitsharesaddress>
#####Parameters:
`account_address`

* Description: bitshares address of the private key, base58 string hash of public key

* Input type: address

#####Aliases:
dumpprivkey


***
#####`bitcoin_encryptwallet`
`bitcoin_encryptwallet <passphrase>`
##### Description: 
Encrypts the wallet with <passphrase>.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypt

* Input type: std::string

#####Aliases:
encryptwallet


***
#####`bitcoin_addnode`
`bitcoin_addnode <node> <command>`
##### Description: 
Attempts add or remove <node> from the peer list or try a connection to <node> once, see network_add_node
#####Parameters:
`node`

* Description: The node (see network_get_peer_info for nodes)

* Input type: ip_endpoint

`command`

* Description: 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once

* Input type: std::string

#####Aliases:
addnode


***
#####`bitcoin_backupwallet`
`bitcoin_backupwallet <destination>`
##### Description: 
Safely backup wallet data to destination, which can be a directory or a path with filename.
#####Parameters:
`destination`

* Description: the full path and filename of wallet file to generate

* Input type: filename

#####Aliases:
backupwallet


***
#####`bitcoin_getaddressesbyaccount`
`bitcoin_getaddressesbyaccount <account_name>`
##### Description: 
Returns the list of addresses for the given account.
#####Parameters:
`account_name`

* Description: the account's name associated with this address list

* Input type: account_name

#####Aliases:
getaddressesbyaccount


***
#####`bitcoin_getbalance`
`bitcoin_getbalance [account_name]`
##### Description: 
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account.
#####Parameters:
`account_name`

* Description: The account to list the balance of.

* Input type: receive_account_name

#####Aliases:
getbalance


***
#####`bitcoin_getblock`
`bitcoin_getblock <block_id>`
##### Description: 
eturns information about the block with the given hash.
#####Parameters:
`block_id`

* Description: the id of the block to return

* Input type: block_id_type

#####Aliases:
getblock


***
#####`bitcoin_getblockcount`
`bitcoin_getblockcount`
##### Description: 
Returns the number of blocks in the longest block chain


***
#####`bitcoin_getblockhash`
`bitcoin_getblockhash <block_number>`
##### Description: 
Returns hash of block in best-block-chain at index provided
#####Parameters:
`block_number`

* Description: index of the block

* Input type: uint32_t



***
#####`bitcoin_getconnectioncount`
`bitcoin_getconnectioncount`
##### Description: 
Returns the number of fully-established connections to other nodes


***
#####`bitcoin_getinfo`
`bitcoin_getinfo`
##### Description: 
Returns an object containing various state info.


***
#####`bitcoin_getnewaddress`
`bitcoin_getnewaddress <account_name>`
##### Description: 
Returns a new bitcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account].
#####Parameters:
`account_name`

* Description: the name you will use to refer to this receive account

* Input type: account_name

#####Aliases:
getnewaddress


***
#####`bitcoin_getreceivedbyaddress`
`bitcoin_getreceivedbyaddress <account_address>`
##### Description: 
Returns the amount received by <bitcoinaddress> in transactions. It correctly handles the case where someone has sent to the address in multiple transactions. 
#####Parameters:
`account_address`

* Description: The received address

* Input type: address

#####Aliases:
getreceivedbyaddress


***
#####`bitcoin_importprivkey`
`bitcoin_importprivkey <wif_key> [account_name] [rescan]`
##### Description: 
Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a rescan is done, looking for existing transactions, see wallet_dump_private_key.
#####Parameters:
`wif_key`

* Description: A private key in bitcoin Wallet Import Format (WIF)

* Input type: wif_private_key

`account_name`

* Description: the name of the account the key should be imported into, if null then the key must belong to an active account

* Input type: account_name

`rescan`

* Description: If true, the wallet will rescan the blockchain looking for transactions that involve this private key

* Input type: bool

#####Aliases:
importprivkey


***
#####`bitcoin_listaccounts`
`bitcoin_listaccounts`
##### Description: 
Returns Object that has account names as keys, account balances as values. TODO: balance in result type is asset
#####Aliases:
listaccounts


***
#####`bitcoin_listtransactions`
`bitcoin_listtransactions [account_name] [count] [from]`
##### Description: 
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.
#####Parameters:
`account_name`

* Description: the name of the account for which the transaction history will be returned

* Input type: account_name

`count`

* Description: the number of transactions will be returned

* Input type: size

`from`

* Description: the position of transaction will be skipped from

* Input type: size

#####Aliases:
listtransactions


***
#####`bitcoin_sendfrom`
`bitcoin_sendfrom <fromaccount> <toaddress> <amount> [comment]`
##### Description: 
TODO: <amount> is a real and is rounded to 8 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful (not in JSON object).
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`toaddress`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendfrom


***
#####`bitcoin_sendmany`
`bitcoin_sendmany <fromaccount> <to_address_amounts> [comment]`
##### Description: 
amounts are double-precision floating point numbers
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_address_amounts`

* Description: the public_key to send

* Input type: map< address, amount >

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendmany


***
#####`bitcoin_sendtoaddress`
`bitcoin_sendtoaddress <address> <amount> [comment]`
##### Description: 
<amount> is a real and is rounded to 8 decimal places. Returns the transaction ID <txid> if successful.
#####Parameters:
`address`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendtoaddress


***
#####`bitcoin_settrxfee`
`bitcoin_settrxfee <amount>`
##### Description: 
<amount> is a real and is rounded to the nearest 0.00000001.
#####Parameters:
`amount`

* Description: the amount of the fee

* Input type: amount

#####Aliases:
settrxfee


***
#####`bitcoin_signmessage`
`bitcoin_signmessage <address> <message>`
##### Description: 
Sign a message with the private key of an address.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`message`

* Description: the massage to sign

* Input type: std::string

#####Aliases:
signmessage


***
#####`bitcoin_validateaddress`
`bitcoin_validateaddress <address>`
##### Description: 
Return information about <address>.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

#####Aliases:
validatemessage


***
#####`bitcoin_verifymessage`
`bitcoin_verifymessage <address> <signature> <message>`
##### Description: 
Verify a signed message.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`signature`

* Description: the signature of the massage

* Input type: std::string

`message`

* Description: the massage signed

* Input type: std::string

#####Aliases:
verifymessage


***
#####`bitcoin_walletlock`
`bitcoin_walletlock`
##### Description: 
Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked.
#####Aliases:
walletlock


***
#####`bitcoin_walletpassphrase`
`bitcoin_walletpassphrase <passphrase> <timeout>`
##### Description: 
Stores the wallet decryption key in memory for <timeout> seconds.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase

`timeout`

* Description: the number of seconds to keep the wallet unlocked

* Input type: time_interval_in_seconds

#####Aliases:
walletpassphrase


***
#####`bitcoin_walletpassphrasechange`
`bitcoin_walletpassphrasechange <oldpassphrase> <newpassphrase>`
##### Description: 
Changes the wallet passphrase from <oldpassphrase> to <newpassphrase>
#####Parameters:
`oldpassphrase`

* Description: the old passphrase for encrypting the wallet

* Input type: passphrase

`newpassphrase`

* Description: the new passphrase for encrypting the wallet

* Input type: passphrase

#####Aliases:
walletpassphrasechange


***
#####`bitcoin_getaccountaddress`
`bitcoin_getaccountaddress <account_name>`
##### Description: 
Returns a current bitshare address for receiving payments to this account. If <account_name> does not exist, it will be created along with an associated new address that will be returned.
#####Parameters:
`account_name`

* Description: the account's name associated with this address

* Input type: account_name

#####Aliases:
getaccountaddress


***
#####`bitcoin_getaccount`
`bitcoin_getaccount <account_address>`
##### Description: 
Returns the account associated with the given address.
#####Parameters:
`account_address`

* Description: the address of this account

* Input type: address

#####Aliases:
getaccount


***
#####`bitcoin_dumpprivkey`
`bitcoin_dumpprivkey <account_address>`
##### Description: 
Reveals the private key corresponding to <bitsharesaddress>
#####Parameters:
`account_address`

* Description: bitshares address of the private key, base58 string hash of public key

* Input type: address

#####Aliases:
dumpprivkey


***
#####`bitcoin_encryptwallet`
`bitcoin_encryptwallet <passphrase>`
##### Description: 
Encrypts the wallet with <passphrase>.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypt

* Input type: std::string

#####Aliases:
encryptwallet


***
#####`bitcoin_addnode`
`bitcoin_addnode <node> <command>`
##### Description: 
Attempts add or remove <node> from the peer list or try a connection to <node> once, see network_add_node
#####Parameters:
`node`

* Description: The node (see network_get_peer_info for nodes)

* Input type: ip_endpoint

`command`

* Description: 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once

* Input type: std::string

#####Aliases:
addnode


***
#####`bitcoin_backupwallet`
`bitcoin_backupwallet <destination>`
##### Description: 
Safely backup wallet data to destination, which can be a directory or a path with filename.
#####Parameters:
`destination`

* Description: the full path and filename of wallet file to generate

* Input type: filename

#####Aliases:
backupwallet


***
#####`bitcoin_getaddressesbyaccount`
`bitcoin_getaddressesbyaccount <account_name>`
##### Description: 
Returns the list of addresses for the given account.
#####Parameters:
`account_name`

* Description: the account's name associated with this address list

* Input type: account_name

#####Aliases:
getaddressesbyaccount


***
#####`bitcoin_getbalance`
`bitcoin_getbalance [account_name]`
##### Description: 
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account.
#####Parameters:
`account_name`

* Description: The account to list the balance of.

* Input type: receive_account_name

#####Aliases:
getbalance


***
#####`bitcoin_getblock`
`bitcoin_getblock <block_id>`
##### Description: 
eturns information about the block with the given hash.
#####Parameters:
`block_id`

* Description: the id of the block to return

* Input type: block_id_type

#####Aliases:
getblock


***
#####`bitcoin_getblockcount`
`bitcoin_getblockcount`
##### Description: 
Returns the number of blocks in the longest block chain


***
#####`bitcoin_getblockhash`
`bitcoin_getblockhash <block_number>`
##### Description: 
Returns hash of block in best-block-chain at index provided
#####Parameters:
`block_number`

* Description: index of the block

* Input type: uint32_t



***
#####`bitcoin_getconnectioncount`
`bitcoin_getconnectioncount`
##### Description: 
Returns the number of fully-established connections to other nodes


***
#####`bitcoin_getinfo`
`bitcoin_getinfo`
##### Description: 
Returns an object containing various state info.


***
#####`bitcoin_getnewaddress`
`bitcoin_getnewaddress <account_name>`
##### Description: 
Returns a new bitcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account].
#####Parameters:
`account_name`

* Description: the name you will use to refer to this receive account

* Input type: account_name

#####Aliases:
getnewaddress


***
#####`bitcoin_getreceivedbyaddress`
`bitcoin_getreceivedbyaddress <account_address>`
##### Description: 
Returns the amount received by <bitcoinaddress> in transactions. It correctly handles the case where someone has sent to the address in multiple transactions. 
#####Parameters:
`account_address`

* Description: The received address

* Input type: address

#####Aliases:
getreceivedbyaddress


***
#####`bitcoin_importprivkey`
`bitcoin_importprivkey <wif_key> [account_name] [rescan]`
##### Description: 
Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a rescan is done, looking for existing transactions, see wallet_dump_private_key.
#####Parameters:
`wif_key`

* Description: A private key in bitcoin Wallet Import Format (WIF)

* Input type: wif_private_key

`account_name`

* Description: the name of the account the key should be imported into, if null then the key must belong to an active account

* Input type: account_name

`rescan`

* Description: If true, the wallet will rescan the blockchain looking for transactions that involve this private key

* Input type: bool

#####Aliases:
importprivkey


***
#####`bitcoin_listaccounts`
`bitcoin_listaccounts`
##### Description: 
Returns Object that has account names as keys, account balances as values. TODO: balance in result type is asset
#####Aliases:
listaccounts


***
#####`bitcoin_listtransactions`
`bitcoin_listtransactions [account_name] [count] [from]`
##### Description: 
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.
#####Parameters:
`account_name`

* Description: the name of the account for which the transaction history will be returned

* Input type: account_name

`count`

* Description: the number of transactions will be returned

* Input type: size

`from`

* Description: the position of transaction will be skipped from

* Input type: size

#####Aliases:
listtransactions


***
#####`bitcoin_sendfrom`
`bitcoin_sendfrom <fromaccount> <toaddress> <amount> [comment]`
##### Description: 
TODO: <amount> is a real and is rounded to 8 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful (not in JSON object).
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`toaddress`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendfrom


***
#####`bitcoin_sendmany`
`bitcoin_sendmany <fromaccount> <to_address_amounts> [comment]`
##### Description: 
amounts are double-precision floating point numbers
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_address_amounts`

* Description: the public_key to send

* Input type: map< address, amount >

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendmany


***
#####`bitcoin_sendtoaddress`
`bitcoin_sendtoaddress <address> <amount> [comment]`
##### Description: 
<amount> is a real and is rounded to 8 decimal places. Returns the transaction ID <txid> if successful.
#####Parameters:
`address`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendtoaddress


***
#####`bitcoin_settrxfee`
`bitcoin_settrxfee <amount>`
##### Description: 
<amount> is a real and is rounded to the nearest 0.00000001.
#####Parameters:
`amount`

* Description: the amount of the fee

* Input type: amount

#####Aliases:
settrxfee


***
#####`bitcoin_signmessage`
`bitcoin_signmessage <address> <message>`
##### Description: 
Sign a message with the private key of an address.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`message`

* Description: the massage to sign

* Input type: std::string

#####Aliases:
signmessage


***
#####`bitcoin_validateaddress`
`bitcoin_validateaddress <address>`
##### Description: 
Return information about <address>.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

#####Aliases:
validatemessage


***
#####`bitcoin_verifymessage`
`bitcoin_verifymessage <address> <signature> <message>`
##### Description: 
Verify a signed message.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`signature`

* Description: the signature of the massage

* Input type: std::string

`message`

* Description: the massage signed

* Input type: std::string

#####Aliases:
verifymessage


***
#####`bitcoin_walletlock`
`bitcoin_walletlock`
##### Description: 
Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked.
#####Aliases:
walletlock


***
#####`bitcoin_walletpassphrase`
`bitcoin_walletpassphrase <passphrase> <timeout>`
##### Description: 
Stores the wallet decryption key in memory for <timeout> seconds.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase

`timeout`

* Description: the number of seconds to keep the wallet unlocked

* Input type: time_interval_in_seconds

#####Aliases:
walletpassphrase


***
#####`bitcoin_walletpassphrasechange`
`bitcoin_walletpassphrasechange <oldpassphrase> <newpassphrase>`
##### Description: 
Changes the wallet passphrase from <oldpassphrase> to <newpassphrase>
#####Parameters:
`oldpassphrase`

* Description: the old passphrase for encrypting the wallet

* Input type: passphrase

`newpassphrase`

* Description: the new passphrase for encrypting the wallet

* Input type: passphrase

#####Aliases:
walletpassphrasechange


***
#####`bitcoin_getaccountaddress`
`bitcoin_getaccountaddress <account_name>`
##### Description: 
Returns a current bitshare address for receiving payments to this account. If <account_name> does not exist, it will be created along with an associated new address that will be returned.
#####Parameters:
`account_name`

* Description: the account's name associated with this address

* Input type: account_name

#####Aliases:
getaccountaddress


***
#####`bitcoin_getaccount`
`bitcoin_getaccount <account_address>`
##### Description: 
Returns the account associated with the given address.
#####Parameters:
`account_address`

* Description: the address of this account

* Input type: address

#####Aliases:
getaccount


***
#####`bitcoin_dumpprivkey`
`bitcoin_dumpprivkey <account_address>`
##### Description: 
Reveals the private key corresponding to <bitsharesaddress>
#####Parameters:
`account_address`

* Description: bitshares address of the private key, base58 string hash of public key

* Input type: address

#####Aliases:
dumpprivkey


***
#####`bitcoin_encryptwallet`
`bitcoin_encryptwallet <passphrase>`
##### Description: 
Encrypts the wallet with <passphrase>.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypt

* Input type: std::string

#####Aliases:
encryptwallet


***
#####`bitcoin_addnode`
`bitcoin_addnode <node> <command>`
##### Description: 
Attempts add or remove <node> from the peer list or try a connection to <node> once, see network_add_node
#####Parameters:
`node`

* Description: The node (see network_get_peer_info for nodes)

* Input type: ip_endpoint

`command`

* Description: 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once

* Input type: std::string

#####Aliases:
addnode


***
#####`bitcoin_backupwallet`
`bitcoin_backupwallet <destination>`
##### Description: 
Safely backup wallet data to destination, which can be a directory or a path with filename.
#####Parameters:
`destination`

* Description: the full path and filename of wallet file to generate

* Input type: filename

#####Aliases:
backupwallet


***
#####`bitcoin_getaddressesbyaccount`
`bitcoin_getaddressesbyaccount <account_name>`
##### Description: 
Returns the list of addresses for the given account.
#####Parameters:
`account_name`

* Description: the account's name associated with this address list

* Input type: account_name

#####Aliases:
getaddressesbyaccount


***
#####`bitcoin_getbalance`
`bitcoin_getbalance [account_name]`
##### Description: 
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account.
#####Parameters:
`account_name`

* Description: The account to list the balance of.

* Input type: receive_account_name

#####Aliases:
getbalance


***
#####`bitcoin_getblock`
`bitcoin_getblock <block_id>`
##### Description: 
eturns information about the block with the given hash.
#####Parameters:
`block_id`

* Description: the id of the block to return

* Input type: block_id_type

#####Aliases:
getblock


***
#####`bitcoin_getblockcount`
`bitcoin_getblockcount`
##### Description: 
Returns the number of blocks in the longest block chain


***
#####`bitcoin_getblockhash`
`bitcoin_getblockhash <block_number>`
##### Description: 
Returns hash of block in best-block-chain at index provided
#####Parameters:
`block_number`

* Description: index of the block

* Input type: uint32_t



***
#####`bitcoin_getconnectioncount`
`bitcoin_getconnectioncount`
##### Description: 
Returns the number of fully-established connections to other nodes


***
#####`bitcoin_getinfo`
`bitcoin_getinfo`
##### Description: 
Returns an object containing various state info.


***
#####`bitcoin_getnewaddress`
`bitcoin_getnewaddress <account_name>`
##### Description: 
Returns a new bitcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account].
#####Parameters:
`account_name`

* Description: the name you will use to refer to this receive account

* Input type: account_name

#####Aliases:
getnewaddress


***
#####`bitcoin_getreceivedbyaddress`
`bitcoin_getreceivedbyaddress <account_address>`
##### Description: 
Returns the amount received by <bitcoinaddress> in transactions. It correctly handles the case where someone has sent to the address in multiple transactions. 
#####Parameters:
`account_address`

* Description: The received address

* Input type: address

#####Aliases:
getreceivedbyaddress


***
#####`bitcoin_importprivkey`
`bitcoin_importprivkey <wif_key> [account_name] [rescan]`
##### Description: 
Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a rescan is done, looking for existing transactions, see wallet_dump_private_key.
#####Parameters:
`wif_key`

* Description: A private key in bitcoin Wallet Import Format (WIF)

* Input type: wif_private_key

`account_name`

* Description: the name of the account the key should be imported into, if null then the key must belong to an active account

* Input type: account_name

`rescan`

* Description: If true, the wallet will rescan the blockchain looking for transactions that involve this private key

* Input type: bool

#####Aliases:
importprivkey


***
#####`bitcoin_listaccounts`
`bitcoin_listaccounts`
##### Description: 
Returns Object that has account names as keys, account balances as values. TODO: balance in result type is asset
#####Aliases:
listaccounts


***
#####`bitcoin_listtransactions`
`bitcoin_listtransactions [account_name] [count] [from]`
##### Description: 
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.
#####Parameters:
`account_name`

* Description: the name of the account for which the transaction history will be returned

* Input type: account_name

`count`

* Description: the number of transactions will be returned

* Input type: size

`from`

* Description: the position of transaction will be skipped from

* Input type: size

#####Aliases:
listtransactions


***
#####`bitcoin_sendfrom`
`bitcoin_sendfrom <fromaccount> <toaddress> <amount> [comment]`
##### Description: 
TODO: <amount> is a real and is rounded to 8 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful (not in JSON object).
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`toaddress`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendfrom


***
#####`bitcoin_sendmany`
`bitcoin_sendmany <fromaccount> <to_address_amounts> [comment]`
##### Description: 
amounts are double-precision floating point numbers
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_address_amounts`

* Description: the public_key to send

* Input type: map< address, amount >

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendmany


***
#####`bitcoin_sendtoaddress`
`bitcoin_sendtoaddress <address> <amount> [comment]`
##### Description: 
<amount> is a real and is rounded to 8 decimal places. Returns the transaction ID <txid> if successful.
#####Parameters:
`address`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendtoaddress


***
#####`bitcoin_settrxfee`
`bitcoin_settrxfee <amount>`
##### Description: 
<amount> is a real and is rounded to the nearest 0.00000001.
#####Parameters:
`amount`

* Description: the amount of the fee

* Input type: amount

#####Aliases:
settrxfee


***
#####`bitcoin_signmessage`
`bitcoin_signmessage <address> <message>`
##### Description: 
Sign a message with the private key of an address.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`message`

* Description: the massage to sign

* Input type: std::string

#####Aliases:
signmessage


***
#####`bitcoin_validateaddress`
`bitcoin_validateaddress <address>`
##### Description: 
Return information about <address>.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

#####Aliases:
validatemessage


***
#####`bitcoin_verifymessage`
`bitcoin_verifymessage <address> <signature> <message>`
##### Description: 
Verify a signed message.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`signature`

* Description: the signature of the massage

* Input type: std::string

`message`

* Description: the massage signed

* Input type: std::string

#####Aliases:
verifymessage


***
#####`bitcoin_walletlock`
`bitcoin_walletlock`
##### Description: 
Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked.
#####Aliases:
walletlock


***
#####`bitcoin_walletpassphrase`
`bitcoin_walletpassphrase <passphrase> <timeout>`
##### Description: 
Stores the wallet decryption key in memory for <timeout> seconds.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase

`timeout`

* Description: the number of seconds to keep the wallet unlocked

* Input type: time_interval_in_seconds

#####Aliases:
walletpassphrase


***
#####`bitcoin_walletpassphrasechange`
`bitcoin_walletpassphrasechange <oldpassphrase> <newpassphrase>`
##### Description: 
Changes the wallet passphrase from <oldpassphrase> to <newpassphrase>
#####Parameters:
`oldpassphrase`

* Description: the old passphrase for encrypting the wallet

* Input type: passphrase

`newpassphrase`

* Description: the new passphrase for encrypting the wallet

* Input type: passphrase

#####Aliases:
walletpassphrasechange


***
#####`bitcoin_getaccountaddress`
`bitcoin_getaccountaddress <account_name>`
##### Description: 
Returns a current bitshare address for receiving payments to this account. If <account_name> does not exist, it will be created along with an associated new address that will be returned.
#####Parameters:
`account_name`

* Description: the account's name associated with this address

* Input type: account_name

#####Aliases:
getaccountaddress


***
#####`bitcoin_getaccount`
`bitcoin_getaccount <account_address>`
##### Description: 
Returns the account associated with the given address.
#####Parameters:
`account_address`

* Description: the address of this account

* Input type: address

#####Aliases:
getaccount


***
#####`bitcoin_dumpprivkey`
`bitcoin_dumpprivkey <account_address>`
##### Description: 
Reveals the private key corresponding to <bitsharesaddress>
#####Parameters:
`account_address`

* Description: bitshares address of the private key, base58 string hash of public key

* Input type: address

#####Aliases:
dumpprivkey


***
#####`bitcoin_encryptwallet`
`bitcoin_encryptwallet <passphrase>`
##### Description: 
Encrypts the wallet with <passphrase>.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypt

* Input type: std::string

#####Aliases:
encryptwallet


***
#####`bitcoin_addnode`
`bitcoin_addnode <node> <command>`
##### Description: 
Attempts add or remove <node> from the peer list or try a connection to <node> once, see network_add_node
#####Parameters:
`node`

* Description: The node (see network_get_peer_info for nodes)

* Input type: ip_endpoint

`command`

* Description: 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once

* Input type: std::string

#####Aliases:
addnode


***
#####`bitcoin_backupwallet`
`bitcoin_backupwallet <destination>`
##### Description: 
Safely backup wallet data to destination, which can be a directory or a path with filename.
#####Parameters:
`destination`

* Description: the full path and filename of wallet file to generate

* Input type: filename

#####Aliases:
backupwallet


***
#####`bitcoin_getaddressesbyaccount`
`bitcoin_getaddressesbyaccount <account_name>`
##### Description: 
Returns the list of addresses for the given account.
#####Parameters:
`account_name`

* Description: the account's name associated with this address list

* Input type: account_name

#####Aliases:
getaddressesbyaccount


***
#####`bitcoin_getbalance`
`bitcoin_getbalance [account_name]`
##### Description: 
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account.
#####Parameters:
`account_name`

* Description: The account to list the balance of.

* Input type: receive_account_name

#####Aliases:
getbalance


***
#####`bitcoin_getblock`
`bitcoin_getblock <block_id>`
##### Description: 
eturns information about the block with the given hash.
#####Parameters:
`block_id`

* Description: the id of the block to return

* Input type: block_id_type

#####Aliases:
getblock


***
#####`bitcoin_getblockcount`
`bitcoin_getblockcount`
##### Description: 
Returns the number of blocks in the longest block chain


***
#####`bitcoin_getblockhash`
`bitcoin_getblockhash <block_number>`
##### Description: 
Returns hash of block in best-block-chain at index provided
#####Parameters:
`block_number`

* Description: index of the block

* Input type: uint32_t



***
#####`bitcoin_getconnectioncount`
`bitcoin_getconnectioncount`
##### Description: 
Returns the number of fully-established connections to other nodes


***
#####`bitcoin_getinfo`
`bitcoin_getinfo`
##### Description: 
Returns an object containing various state info.


***
#####`bitcoin_getnewaddress`
`bitcoin_getnewaddress <account_name>`
##### Description: 
Returns a new bitcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account].
#####Parameters:
`account_name`

* Description: the name you will use to refer to this receive account

* Input type: account_name

#####Aliases:
getnewaddress


***
#####`bitcoin_getreceivedbyaddress`
`bitcoin_getreceivedbyaddress <account_address>`
##### Description: 
Returns the amount received by <bitcoinaddress> in transactions. It correctly handles the case where someone has sent to the address in multiple transactions. 
#####Parameters:
`account_address`

* Description: The received address

* Input type: address

#####Aliases:
getreceivedbyaddress


***
#####`bitcoin_importprivkey`
`bitcoin_importprivkey <wif_key> [account_name] [rescan]`
##### Description: 
Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a rescan is done, looking for existing transactions, see wallet_dump_private_key.
#####Parameters:
`wif_key`

* Description: A private key in bitcoin Wallet Import Format (WIF)

* Input type: wif_private_key

`account_name`

* Description: the name of the account the key should be imported into, if null then the key must belong to an active account

* Input type: account_name

`rescan`

* Description: If true, the wallet will rescan the blockchain looking for transactions that involve this private key

* Input type: bool

#####Aliases:
importprivkey


***
#####`bitcoin_listaccounts`
`bitcoin_listaccounts`
##### Description: 
Returns Object that has account names as keys, account balances as values. TODO: balance in result type is asset
#####Aliases:
listaccounts


***
#####`bitcoin_listtransactions`
`bitcoin_listtransactions [account_name] [count] [from]`
##### Description: 
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.
#####Parameters:
`account_name`

* Description: the name of the account for which the transaction history will be returned

* Input type: account_name

`count`

* Description: the number of transactions will be returned

* Input type: size

`from`

* Description: the position of transaction will be skipped from

* Input type: size

#####Aliases:
listtransactions


***
#####`bitcoin_sendfrom`
`bitcoin_sendfrom <fromaccount> <toaddress> <amount> [comment]`
##### Description: 
TODO: <amount> is a real and is rounded to 8 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful (not in JSON object).
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`toaddress`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendfrom


***
#####`bitcoin_sendmany`
`bitcoin_sendmany <fromaccount> <to_address_amounts> [comment]`
##### Description: 
amounts are double-precision floating point numbers
#####Parameters:
`fromaccount`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_address_amounts`

* Description: the public_key to send

* Input type: map< address, amount >

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendmany


***
#####`bitcoin_sendtoaddress`
`bitcoin_sendtoaddress <address> <amount> [comment]`
##### Description: 
<amount> is a real and is rounded to 8 decimal places. Returns the transaction ID <txid> if successful.
#####Parameters:
`address`

* Description: the address to send

* Input type: address

`amount`

* Description: the amount of shares to transfer

* Input type: amount

`comment`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
sendtoaddress


***
#####`bitcoin_settrxfee`
`bitcoin_settrxfee <amount>`
##### Description: 
<amount> is a real and is rounded to the nearest 0.00000001.
#####Parameters:
`amount`

* Description: the amount of the fee

* Input type: amount

#####Aliases:
settrxfee


***
#####`bitcoin_signmessage`
`bitcoin_signmessage <address> <message>`
##### Description: 
Sign a message with the private key of an address.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`message`

* Description: the massage to sign

* Input type: std::string

#####Aliases:
signmessage


***
#####`bitcoin_validateaddress`
`bitcoin_validateaddress <address>`
##### Description: 
Return information about <address>.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

#####Aliases:
validatemessage


***
#####`bitcoin_verifymessage`
`bitcoin_verifymessage <address> <signature> <message>`
##### Description: 
Verify a signed message.
#####Parameters:
`address`

* Description: the address of the private key

* Input type: address

`signature`

* Description: the signature of the massage

* Input type: std::string

`message`

* Description: the massage signed

* Input type: std::string

#####Aliases:
verifymessage


***
#####`bitcoin_walletlock`
`bitcoin_walletlock`
##### Description: 
Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked.
#####Aliases:
walletlock


***
#####`bitcoin_walletpassphrase`
`bitcoin_walletpassphrase <passphrase> <timeout>`
##### Description: 
Stores the wallet decryption key in memory for <timeout> seconds.
#####Parameters:
`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase

`timeout`

* Description: the number of seconds to keep the wallet unlocked

* Input type: time_interval_in_seconds

#####Aliases:
walletpassphrase


***
#####`bitcoin_walletpassphrasechange`
`bitcoin_walletpassphrasechange <oldpassphrase> <newpassphrase>`
##### Description: 
Changes the wallet passphrase from <oldpassphrase> to <newpassphrase>
#####Parameters:
`oldpassphrase`

* Description: the old passphrase for encrypting the wallet

* Input type: passphrase

`newpassphrase`

* Description: the new passphrase for encrypting the wallet

* Input type: passphrase

#####Aliases:
walletpassphrasechange