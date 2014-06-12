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
