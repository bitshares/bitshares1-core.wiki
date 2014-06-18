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
#####`wait`
`wait <wait_time>`
##### Description: 
wait for specified amount of time
#####Parameters:
`wait_time`

* Description: time in seconds to wait before accepting more input

* Input type: uint32_t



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
#####`meta_help`
`meta_help`
##### Description: 
Returns help information as JSON data


***
#####`list_errors`
`list_errors [start_time]`
##### Description: 
returns a list of notable errors
#####Parameters:
`start_time`

* Description: time of the first error

* Input type: timestamp

#####Aliases:
errors


***
#####`list_errors_brief`
`list_errors_brief [start_time]`
##### Description: 
returns a list of short summaries of notable errors
#####Parameters:
`start_time`

* Description: time of the first error

* Input type: timestamp



***
#####`write_errors_to_file`
`write_errors_to_file [path] [start_time]`
##### Description: 
writes a list of notable errors to a file
#####Parameters:
`path`

* Description: Where to dump the log file

* Input type: string

`start_time`

* Description: time of the first error

* Input type: timestamp