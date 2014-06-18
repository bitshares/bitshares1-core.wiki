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
#####`network_list_potential_peers`
`network_list_potential_peers`
##### Description: 
Returns list of potential peers