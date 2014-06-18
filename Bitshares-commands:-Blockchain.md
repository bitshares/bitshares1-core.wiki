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
#####`blockchain_get_transactions_for_block`
`blockchain_get_transactions_for_block <block_id>`
##### Description: 
Retrieves the detailed transaction information for a block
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
`blockchain_get_account_record_by_id <account_id>`
##### Description: 
Retrieves the name record for the given account_id
#####Parameters:
`account_id`

* Description: the id of the name record to retrieve

* Input type: account_id_type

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
#####`blockchain_list_current_round_active_delegates`
`blockchain_list_current_round_active_delegates`
##### Description: 
returns the order of delegates that is fixed for the current round
#####Aliases:
current_delegates


***
#####`blockchain_list_blocks`
`blockchain_list_blocks [first_block_number] [limit]`
##### Description: 
Returns the block headers for blocks in a range
#####Parameters:
`first_block_number`

* Description: the first block to list

* Input type: int32_t

`limit`

* Description: the maximum number of blocks to return

* Input type: uint32_t

#####Aliases:
list_blocks


***
#####`blockchain_export_fork_graph`
`blockchain_export_fork_graph [start_block] [end_block] [filename]`
##### Description: 
dumps the fork data to graphviz format
#####Parameters:
`start_block`

* Description: the first block number to consider

* Input type: uint32_t

`end_block`

* Description: the last block number to consider

* Input type: uint32_t

`filename`

* Description: the filename to save to

* Input type: string

#####Aliases:
export_forks


***
#####`blockchain_list_forks`
`blockchain_list_forks`
##### Description: 
returns a list of all blocks for which there is a fork off of the main chain
#####Aliases:
list_forks


***
#####`blockchain_get_delegate_block_stats`
`blockchain_get_delegate_block_stats <delegate_id>`
##### Description: 
Query the block production stats for a particular delegate
#####Parameters:
`delegate_id`

* Description: Delegate whose block stats to query

* Input type: account_id_type
