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
#####`blockchain_get_blockhash`
`blockchain_get_blockhash <block_number>`
##### Description: 
Returns hash of block in best-block-chain at index provided
#####Parameters:
`block_number`

* Description: index of the block

* Input type: uint32_t

#####Aliases:
getblockhash


***
#####`blockchain_get_blockcount`
`blockchain_get_blockcount`
##### Description: 
Returns the number of blocks in the longest block chain
#####Aliases:
getblockcount


***
#####`blockchain_get_security_state`
`blockchain_get_security_state`
##### Description: 
Returns information about blockchain security level
#####Aliases:
alert_state
security_state


***
#####`blockchain_list_registered_accounts`
`blockchain_list_registered_accounts [first_account_name] [limit]`
##### Description: 
Returns registered accounts starting with a given name upto a the limit provided
#####Parameters:
`first_account_name`

* Description: the first account name to include

* Input type: account_name

`limit`

* Description: the maximum number of items to list

* Input type: int32_t



***
#####`blockchain_list_registered_assets`
`blockchain_list_registered_assets [first_symbol] [limit]`
##### Description: 
Returns registered assets starting with a given name upto a the limit provided
#####Parameters:
`first_symbol`

* Description: the prefix of the first asset symbol name to include

* Input type: asset_symbol

`limit`

* Description: the maximum number of items to list

* Input type: int32_t



***
#####`blockchain_get_pending_transactions`
`blockchain_get_pending_transactions`
##### Description: 
Return a list of transactions that are not yet in a block.


***
#####`blockchain_get_transaction`
`blockchain_get_transaction <transaction_id> [exact]`
##### Description: 
Get detailed information about an in-wallet transaction
#####Parameters:
`transaction_id`

* Description: the base58 transaction ID to return

* Input type: string

`exact`

* Description: whether or not a partial match is ok

* Input type: bool



***
#####`blockchain_get_block`
`blockchain_get_block <block_id>`
##### Description: 
Retrieves the block header for the given block hash
#####Parameters:
`block_id`

* Description: the id of the block to return

* Input type: block_id_type



***
#####`blockchain_get_block_by_number`
`blockchain_get_block_by_number <block_number>`
##### Description: 
Retrieves the block header for the given block number
#####Parameters:
`block_number`

* Description: the number of the block to return

* Input type: uint32_t



***
#####`blockchain_get_account_record`
`blockchain_get_account_record <account_name>`
##### Description: 
Retrieves the name record
#####Parameters:
`account_name`

* Description: the name of the account retrieve

* Input type: account_name

#####Aliases:
blockchain_get_name


***
#####`blockchain_get_account_record_by_id`
`blockchain_get_account_record_by_id <name_id>`
##### Description: 
Retrieves the name record for the given name_id
#####Parameters:
`name_id`

* Description: the id of the name record to retrieve

* Input type: name_id_type

#####Aliases:
blockchain_get_name_by_id


***
#####`blockchain_get_asset_record`
`blockchain_get_asset_record <symbol>`
##### Description: 
Retrieves the asset record by the ticker symbol
#####Parameters:
`symbol`

* Description: the ticker symbol to retrieve

* Input type: asset_symbol

#####Aliases:
blockchain_get_asset


***
#####`blockchain_get_asset_record_by_id`
`blockchain_get_asset_record_by_id <asset_id>`
##### Description: 
Retrieves the asset record by the id
#####Parameters:
`asset_id`

* Description: the id of the asset to retrieve

* Input type: asset_id_type

#####Aliases:
blockchain_get_asset_by_id


***
#####`blockchain_list_delegates`
`blockchain_list_delegates [first] [count]`
##### Description: 
Returns the list of delegates sorted by vote
#####Parameters:
`first`

* Description: 

* Input type: uint32_t

`count`

* Description: 

* Input type: uint32_t

#####Aliases:
blockchain_get_delegates


***
#####`blockchain_list_proposals`
`blockchain_list_proposals [first] [count]`
##### Description: 
Returns the list of delegates sorted by vote
#####Parameters:
`first`

* Description: 

* Input type: uint32_t

`count`

* Description: 

* Input type: uint32_t

#####Aliases:
blockchain_get_proposals


***
#####`blockchain_get_proposal_votes`
`blockchain_get_proposal_votes <proposal_id>`
##### Description: 
Returns the list votes filed for a given proposal.
#####Parameters:
`proposal_id`

* Description: The ID of the proposal that votes will be returned for.

* Input type: proposal_id

#####Aliases:
get_proposal_votes


***
#####`blockchain_market_list_bids`
`blockchain_market_list_bids <quote_symbol> <base_symbol> [limit]`
##### Description: 
Returns the bid side of the order book for a given market
#####Parameters:
`quote_symbol`

* Description: the symbol name the market is quoted in

* Input type: asset_symbol

`base_symbol`

* Description: the item being bought in this market

* Input type: asset_symbol

`limit`

* Description: the maximum number of items to return, -1 for all

* Input type: int64_t

#####Aliases:
market_bids


***
#####`about`
`about`
##### Description: 
Returns version number and associated information for this client


***
#####`get_info`
`get_info`
##### Description: 
Returns version number and associated information for this client
#####Aliases:
getinfo
info


***
#####`blockchain_get_config`
`blockchain_get_config`
##### Description: 
Returns static configuration parameters about the blockchain.
#####Aliases:
getconfig
get_config
config


***
#####`stop`
`stop`
##### Description: 
shut down the RPC server and exit this client
#####Aliases:
quit
exit


***
#####`help`
`help [command_name]`
##### Description: 
display a list of commands, or detailed help on an individual command
#####Parameters:
`command_name`

* Description: the name of the method to get detailed help, or omit this for a list of commands

* Input type: method_name

#####Aliases:
h


***
#####`validate_address`
`validate_address <address>`
##### Description: 
Return information about given BitShares address
#####Parameters:
`address`

* Description: the address or public key to validate

* Input type: std::string



***
#####`execute_command_line`
`execute_command_line <input>`
##### Description: 
Execute the given command as if it were typed on the CLI
#####Parameters:
`input`

* Description: The entire command input as if it were a CLI input

* Input type: passphrase



***
#####`network_add_node`
`network_add_node <node> <command>`
##### Description: 
Attempts add or remove <node> from the peer list or try a connection to <node> once
#####Parameters:
`node`

* Description: The node (see network_get_peer_info for nodes)

* Input type: ip_endpoint

`command`

* Description: 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once

* Input type: std::string



***
#####`network_get_connection_count`
`network_get_connection_count`
##### Description: 
Returns the number of fully-established connections to other nodes


***
#####`network_get_peer_info`
`network_get_peer_info`
##### Description: 
Returns data about each connected node


***
#####`network_broadcast_transaction`
`network_broadcast_transaction <transaction_to_broadcast>`
##### Description: 
Broadcast a previously-created signed transaction to the network
#####Parameters:
`transaction_to_broadcast`

* Description: The transaction to broadcast to the network

* Input type: signed_transaction



***
#####`network_set_advanced_node_parameters`
`network_set_advanced_node_parameters <params>`
##### Description: 
Sets advanced node parameters, used for setting up automated tests
#####Parameters:
`params`

* Description: A JSON object containing the name/value pairs for the parameters to set

* Input type: json_object



***
#####`network_get_advanced_node_parameters`
`network_get_advanced_node_parameters`
##### Description: 
Sets advanced node parameters, used for setting up automated tests


***
#####`network_get_transaction_propagation_data`
`network_get_transaction_propagation_data <transaction_id>`
##### Description: 
Returns the time the transaction was first seen by this client
#####Parameters:
`transaction_id`

* Description: the id of the transaction

* Input type: transaction_id



***
#####`network_get_block_propagation_data`
`network_get_block_propagation_data <block_hash>`
##### Description: 
Returns the time the block was first seen by this client
#####Parameters:
`block_hash`

* Description: the id of the block

* Input type: block_id_type



***
#####`network_set_allowed_peers`
`network_set_allowed_peers <allowed_peers>`
##### Description: 
Sets the list of peers this node is allowed to connect to
#####Parameters:
`allowed_peers`

* Description: the list of allowable peers

* Input type: node_id_list



***
#####`network_get_info`
`network_get_info`
##### Description: 
Returns assorted information about the network settings and connections


***
#####`wallet_get_info`
`wallet_get_info`
##### Description: 
Extra information about the wallet.


***
#####`wallet_open_file`
`wallet_open_file <wallet_file>`
##### Description: 
Opens the wallet at the given path
#####Parameters:
`wallet_file`

* Description: the full path and filename of the wallet to open

* Input type: filename



***
#####`wallet_open`
`wallet_open <wallet_name>`
##### Description: 
Opens the wallet of the given name
#####Parameters:
`wallet_name`

* Description: the name of the wallet to open

* Input type: wallet_name

#####Aliases:
open


***
#####`wallet_create`
`wallet_create <wallet_name> <new_passphrase> [brain_key]`
##### Description: 
Creates a wallet with the given name
#####Parameters:
`wallet_name`

* Description: name of the wallet to create

* Input type: wallet_name

`new_passphrase`

* Description: a passphrase for encrypting the wallet

* Input type: new_passphrase

`brain_key`

* Description: a strong passphrase that will be used to generate all private keys, defaults to a large random number

* Input type: new_passphrase



***
#####`wallet_get_name`
`wallet_get_name`
##### Description: 
Returns the wallet name passed to wallet_open


***
#####`wallet_import_private_key`
`wallet_import_private_key <wif_key> [account_name] [create_new_account] [rescan]`
##### Description: 
Loads the private key into the specified account
#####Parameters:
`wif_key`

* Description: A private key in bitcoin Wallet Import Format (WIF)

* Input type: wif_private_key

`account_name`

* Description: the name of the account the key should be imported into, if null then the key must belong to an active account

* Input type: account_name

`create_new_account`

* Description: If true, the wallet will attempt to create a new account for the name provided rather than import the key into an existing account

* Input type: bool

`rescan`

* Description: If true, the wallet will rescan the blockchain looking for transactions that involve this private key

* Input type: bool

#####Aliases:
import_key


***
#####`wallet_import_bitcoin`
`wallet_import_bitcoin <wallet_filename> <passphrase> <account_name>`
##### Description: 
Imports a bitcoin wallet
#####Parameters:
`wallet_filename`

* Description: the path to the bitcoin wallet you would like to import.

* Input type: filename

`passphrase`

* Description: the bitcoin wallet's password, not your bitshares wallet password.

* Input type: passphrase

`account_name`

* Description: the account name to receive the contents of the wallet, you must create this account first if it does not exist.

* Input type: account_name



***
#####`wallet_import_armory`
`wallet_import_armory <wallet_filename> <passphrase> <account_name>`
##### Description: 
Imports a armory wallet
#####Parameters:
`wallet_filename`

* Description: the armory wallet

* Input type: filename

`passphrase`

* Description: the wallet's password

* Input type: passphrase

`account_name`

* Description: the account name to receive the contents of the wallet

* Input type: account_name



***
#####`wallet_import_electrum`
`wallet_import_electrum <wallet_filename> <passphrase> <account_name>`
##### Description: 
Imports a electrum wallet
#####Parameters:
`wallet_filename`

* Description: the electrum wallet

* Input type: filename

`passphrase`

* Description: the wallet's password

* Input type: passphrase

`account_name`

* Description: the account name to receive the contents of the wallet

* Input type: account_name



***
#####`wallet_import_multibit`
`wallet_import_multibit <wallet_filename> <passphrase> <account_name>`
##### Description: 
Imports a multibit wallet
#####Parameters:
`wallet_filename`

* Description: the multibit wallet

* Input type: filename

`passphrase`

* Description: the wallet's password

* Input type: passphrase

`account_name`

* Description: the account name to receive the contents of the wallet

* Input type: account_name



***
#####`wallet_import_keyhotee`
`wallet_import_keyhotee <firstname> <middlename> <lastname> <brainkey> <keyhoteeid>`
##### Description: 
Create the key from keyhotee config and import it to the wallet, creating a new account using this key
#####Parameters:
`firstname`

* Description: first name in keyhotee profile config, for salting the seed of private key

* Input type: name

`middlename`

* Description: middle name in keyhotee profile config, for salting the seed of private key

* Input type: name

`lastname`

* Description: last name in keyhotee profile config, for salting the seed of private key

* Input type: name

`brainkey`

* Description: brainkey in keyhotee profile config, for salting the seed of private key

* Input type: brainkey

`keyhoteeid`

* Description: using keyhotee id as account name

* Input type: keyhoteeid



***
#####`wallet_close`
`wallet_close`
##### Description: 
Closes the curent wallet if one is open
#####Aliases:
close


***
#####`wallet_export_to_json`
`wallet_export_to_json <json_filename>`
##### Description: 
Exports the current wallet to a JSON file
#####Parameters:
`json_filename`

* Description: the full path and filename of JSON file to generate

* Input type: filename



***
#####`wallet_create_from_json`
`wallet_create_from_json <json_filename> <wallet_name>`
##### Description: 
Creates a new wallet from an exported JSON file
#####Parameters:
`json_filename`

* Description: the full path and filename of JSON wallet to import

* Input type: filename

`wallet_name`

* Description: name of the wallet to create

* Input type: wallet_name



***
#####`wallet_account_transaction_history`
`wallet_account_transaction_history [account_name]`
##### Description: 
Lists all transactions for the specified account
#####Parameters:
`account_name`

* Description: the name of the account for which the transaction history will be returned

* Input type: account_name

#####Aliases:
history


***
#####`wallet_clear_pending_transactions`
`wallet_clear_pending_transactions`
##### Description: 
Clear "stuck" pending transactions from the wallet.


***
#####`wallet_lock`
`wallet_lock`
##### Description: 
Lock the private keys in wallet, disables spending commands until unlocked
#####Aliases:
lock


***
#####`wallet_unlock`
`wallet_unlock <timeout> <passphrase>`
##### Description: 
Unlock the private keys in the wallet to enable spending operations
#####Parameters:
`timeout`

* Description: the number of seconds to keep the wallet unlocked

* Input type: time_interval_in_seconds

`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase

#####Aliases:
unlock


***
#####`wallet_change_passphrase`
`wallet_change_passphrase <passphrase>`
##### Description: 
Change the password of the current wallet
#####Parameters:
`passphrase`

* Description: the passphrase for encrypting the wallet

* Input type: passphrase



***
#####`wallet_list`
`wallet_list`
##### Description: 
Return a list of wallets in the current data directory


***
#####`wallet_account_create`
`wallet_account_create <account_name> [private_data]`
##### Description: 
Add new account for receiving payments
#####Parameters:
`account_name`

* Description: the name you will use to refer to this receive account

* Input type: account_name

`private_data`

* Description: Extra data to store with this account record

* Input type: json_variant

#####Aliases:
wallet_create_account
create_account


***
#####`wallet_set_delegate_trust_level`
`wallet_set_delegate_trust_level <delegate_name> [trust_level]`
##### Description: 
Updates the trust placed in a given delegate
#####Parameters:
`delegate_name`

* Description: the name of the delegate to set trust level on

* Input type: account_name

`trust_level`

* Description: Positive for Trust, Negative for Distrust, 0 for Neutral

* Input type: int32_t

#####Aliases:
trust
set_trust


***
#####`wallet_add_contact_account`
`wallet_add_contact_account <account_name> <account_key>`
##### Description: 
Add new account for sending payments
#####Parameters:
`account_name`

* Description: the name you will use to refer to this sending account

* Input type: account_name

`account_key`

* Description: the key associated with this sending account

* Input type: public_key



***
#####`wallet_get_pretty_transaction`
`wallet_get_pretty_transaction <transaction>`
##### Description: 
Return a pretty JSON representation of a transaction
#####Parameters:
`transaction`

* Description: the transaction to pretty-print

* Input type: signed_transaction



***
#####`wallet_multipart_transfer`
`wallet_multipart_transfer <amount_to_transfer> <asset_symbol> <from_account_name> <to_account_name> [memo_message]`
##### Description: 
Sends given amount to the given address, assumes shares in DAC.  This transfer will occur using multiple transactions as necessary to maximize your privacy, but will be more costly.
#####Parameters:
`amount_to_transfer`

* Description: the amount of shares to transfer, will be multiplied by the precision associated by asset_symbol

* Input type: real_amount

`asset_symbol`

* Description: the asset to transfer

* Input type: asset_symbol

`from_account_name`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_account_name`

* Description: the account to transfer the shares to

* Input type: receive_account_name

`memo_message`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
multipart_transfer


***
#####`wallet_transfer`
`wallet_transfer <amount_to_transfer> <asset_symbol> <from_account_name> <to_account_name> [memo_message]`
##### Description: 
Sends given amount to the given address, assumes shares in DAC.  This transfer will occur in a single transaction and will be cheaper, but may reduce your privacy.
#####Parameters:
`amount_to_transfer`

* Description: the amount of shares to transfer

* Input type: real_amount

`asset_symbol`

* Description: the asset to transfer

* Input type: asset_symbol

`from_account_name`

* Description: the source account(s) to draw the shares from

* Input type: sending_account_name

`to_account_name`

* Description: the account to transfer the shares to

* Input type: receive_account_name

`memo_message`

* Description: a memo to store with the transaction

* Input type: std::string

#####Aliases:
transfer


***
#####`wallet_rescan_blockchain`
`wallet_rescan_blockchain [first_block_number] [num_blocks]`
##### Description: 
Scans the transaction history for operations relevant to this wallet.
#####Parameters:
`first_block_number`

* Description: the first block to scan

* Input type: uint32_t

`num_blocks`

* Description: the number of blocks to scan

* Input type: uint32_t

#####Aliases:
scan


***
#####`wallet_account_register`
`wallet_account_register <account_name> <pay_from_account> [public_data] [as_delegate]`
##### Description: 
Updates the data published about a given account
#####Parameters:
`account_name`

* Description: the account that will be updated

* Input type: account_name

`pay_from_account`

* Description: the account from which fees will be paid

* Input type: account_name

`public_data`

* Description: public data about the account

* Input type: json_variant

`as_delegate`

* Description: true if account_name should be upgraded to a delegate.

* Input type: bool

#####Aliases:
register


***
#####`wallet_account_update_registration`
`wallet_account_update_registration <account_name> <pay_from_account> [public_data] [as_delegate]`
##### Description: 
Updates the data published about a given account
#####Parameters:
`account_name`

* Description: the account that will be updated

* Input type: account_name

`pay_from_account`

* Description: the account from which fees will be paid

* Input type: account_name

`public_data`

* Description: public data about the account

* Input type: json_variant

`as_delegate`

* Description: true if account_name should be upgraded to a delegate.

* Input type: bool

#####Aliases:
update_registration


***
#####`wallet_list_contact_accounts`
`wallet_list_contact_accounts`
##### Description: 
Lists all foreign addresses and their labels associated with this wallet


***
#####`wallet_list_receive_accounts`
`wallet_list_receive_accounts`
##### Description: 
TODO: wrong description? Lists all foreign addresses and their labels associated with this wallet


***
#####`wallet_get_account`
`wallet_get_account <account_name>`
##### Description: 
TODO: wrong description? Lists all foreign addresses and their labels associated with this wallet
#####Parameters:
`account_name`

* Description: the name of the account to retrieve

* Input type: account_name



***
#####`wallet_remove_contact_account`
`wallet_remove_contact_account <account_name>`
##### Description: 
Remove a contact account from your wallet
#####Parameters:
`account_name`

* Description: the name of the contact

* Input type: account_name



***
#####`wallet_account_rename`
`wallet_account_rename <current_account_name> <new_account_name>`
##### Description: 
Rename an account in wallet
#####Parameters:
`current_account_name`

* Description: the current name of the account

* Input type: account_name

`new_account_name`

* Description: the new name for the account

* Input type: new_account_name

#####Aliases:
wallet_rename_account


***
#####`wallet_asset_create`
`wallet_asset_create <symbol> <asset_name> <issuer_name> [description] [data] [maximum_share_supply] [precision]`
##### Description: 
Creates a new user issued asset
#####Parameters:
`symbol`

* Description: the ticker symbol for the new asset

* Input type: asset_symbol

`asset_name`

* Description: the name of the asset

* Input type: std::string

`issuer_name`

* Description: the name of the issuer of the asset

* Input type: std::string

`description`

* Description: a description of the asset

* Input type: std::string

`data`

* Description: arbitrary data attached to the asset

* Input type: json_variant

`maximum_share_supply`

* Description: the maximum number of shares of the asset

* Input type: int64_t

`precision`

* Description: defines where the decimal should be displayed, must be a power of 10

* Input type: int64_t



***
#####`wallet_asset_issue`
`wallet_asset_issue <amount> <symbol> <to_account_name> <memo_message>`
##### Description: 
Issues new shares of a given asset type
#####Parameters:
`amount`

* Description: the amount of shares to issue

* Input type: real_amount

`symbol`

* Description: the ticker symbol for asset

* Input type: asset_symbol

`to_account_name`

* Description: the name of the account to receive the shares

* Input type: account_name

`memo_message`

* Description: the memo to send to the receiver

* Input type: std::string



***
#####`wallet_submit_proposal`
`wallet_submit_proposal <delegate_account_name> <subject> <body> <proposal_type> <data>`
##### Description: 
Submit a proposal to the delegates for voting
#####Parameters:
`delegate_account_name`

* Description: the delegate account proposing the issue

* Input type: account_name

`subject`

* Description: the subject of the proposal

* Input type: std::string

`body`

* Description: the body of the proposal

* Input type: std::string

`proposal_type`

* Description: the type of the proposal

* Input type: std::string

`data`

* Description: the name of the account to receive the shares

* Input type: json_variant



***
#####`wallet_vote_proposal`
`wallet_vote_proposal <name> <proposal_id> <vote> [message]`
##### Description: 
Vote on a proposal
#####Parameters:
`name`

* Description: the name of the account to vote with

* Input type: account_name

`proposal_id`

* Description: the id of the proposal to vote on

* Input type: proposal_id

`vote`

* Description: your vote

* Input type: vote_type

`message`

* Description: comment to go along with vote

* Input type: std::string



***
#####`wallet_list_unspent_balances`
`wallet_list_unspent_balances [account_name] [symbol]`
##### Description: 
Lists the unspent balances that are controlled by this wallet
#####Parameters:
`account_name`

* Description: the account for which unspent balances should be listed

* Input type: account_name

`symbol`

* Description: The symbol to filter by, '*' for all

* Input type: asset_symbol



***
#####`wallet_account_balance`
`wallet_account_balance [account_name]`
##### Description: 
Lists the total balances of all accounts sorted by account and asset
#####Parameters:
`account_name`

* Description: the account to get a balance for, '*' or ''.  If '*' or '' then all accounts will be returned

* Input type: account_name

#####Aliases:
balance


***
#####`wallet_account_list_public_keys`
`wallet_account_list_public_keys [account_name]`
##### Description: 
Lists all public keys in this account
#####Parameters:
`account_name`

* Description: the account for which public keys should be listed

* Input type: account_name

#####Aliases:
public_keys


***
#####`wallet_withdraw_delegate_pay`
`wallet_withdraw_delegate_pay <delegate_name> <to_account_name> <amount_to_withdraw> <memo>`
##### Description: 
Used to transfer some of the delegates pay from their balance
#####Parameters:
`delegate_name`

* Description: the delegate who's pay is being cashed out

* Input type: account_name

`to_account_name`

* Description: the account that should receive the funds

* Input type: account_name

`amount_to_withdraw`

* Description: the amount to withdraw

* Input type: share_type

`memo`

* Description: memo to add to transaction

* Input type: std::string

#####Aliases:
pay_delegate


***
#####`wallet_set_priority_fee`
`wallet_set_priority_fee <fee>`
##### Description: 
Used to set the priority fee for new transactions. Return current fee if no parameter is provided.
#####Parameters:
`fee`

* Description: the prioty fee to be setted.

* Input type: amount

#####Aliases:
set_priority_fee


***
#####`wallet_market_submit_bid`
`wallet_market_submit_bid <from_account_name> <quantity> <quantity_symbol> <quote_price> <quote_symbol>`
##### Description: 
Used to place a request to buy a quantity of assets at a price specified in another asset
#####Parameters:
`from_account_name`

* Description: the account that will provide funds for the bid

* Input type: account_name

`quantity`

* Description: the quantity of items you would like to buy

* Input type: real_amount

`quantity_symbol`

* Description: the type of items you would like to buy

* Input type: asset_symbol

`quote_price`

* Description: the price you would like to pay

* Input type: real_amount

`quote_symbol`

* Description: the type of asset you would like to pay with

* Input type: asset_symbol

#####Aliases:
bid


***
#####`wallet_market_order_list`
`wallet_market_order_list <quote_symbol> <base_symbol> [limit]`
##### Description: 
List an order list of a specific market
#####Parameters:
`quote_symbol`

* Description: the quote symbol of the market

* Input type: asset_symbol

`base_symbol`

* Description: the base symbol of the market

* Input type: asset_symbol

`limit`

* Description: the maximum number of items to return

* Input type: int64_t

#####Aliases:
list_orders


***
#####`wallet_market_cancel_order`
`wallet_market_cancel_order <order_id>`
##### Description: 
Cancel an order
#####Parameters:
`order_id`

* Description: the address of the order to cancel

* Input type: address

#####Aliases:
cancel_order


***
#####`wallet_dump_private_key`
`wallet_dump_private_key <account_address>`
##### Description: 
Reveals the private key corresponding to <bitsharesaddress>
#####Parameters:
`account_address`

* Description: bitshares address of the private key, base58 string hash of public key

* Input type: address

#####Aliases:
dump_private_key
