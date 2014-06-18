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
`wallet_dump_private_key <address_or_public_key>`
##### Description: 
Reveals the private key corresponding to an address or public key
#####Parameters:
`address_or_public_key`

* Description: a public key or address (based on hash of public key) of the private key

* Input type: std::string

#####Aliases:
dump_private_key


***
#####`wallet_account_vote_summary`
`wallet_account_vote_summary <account_name>`
##### Description: 
Returns the allocation of votes by this account
#####Parameters:
`account_name`

* Description: the account to report votes on

* Input type: account_name

#####Aliases:
votes


***
#####`wallet_account_export_private_key`
`wallet_account_export_private_key <account_name>`
##### Description: 
returns the private key for this account in WIF format
#####Parameters:
`account_name`

* Description: the name of the account key to export

* Input type: account_name



***
#####`wallet_set_gui_setting`
`wallet_set_gui_setting <name> <value>`
##### Description: 
Set a property in the GUI settings DB
#####Parameters:
`name`

* Description: the name of the setting to set

* Input type: string

`value`

* Description: the value to set the setting to

* Input type: variant



***
#####`wallet_get_gui_setting`
`wallet_get_gui_setting <name>`
##### Description: 
Get the value of the given setting
#####Parameters:
`name`

* Description: The name of the setting to fetch

* Input type: string