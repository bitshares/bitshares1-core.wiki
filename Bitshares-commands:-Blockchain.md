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