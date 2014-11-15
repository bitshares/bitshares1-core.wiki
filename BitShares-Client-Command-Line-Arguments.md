These flags can be passed to the BitShares client when it is executed.

***
#####`--help`
##### Description: 
Display this help message and exit.
##### Value Type:
none

***
#####`--version`
##### Description: 
Print version information and exit.
##### Value Type:
none

***
#####`--data-dir`
##### Description: 
Set client data directory.
##### Value Type:
string

***
#####`--genesis-config`
##### Description: 
Generate a genesis state with the given JSON file instead of using the built-in genesis block (only accepted when the blockchain is empty).
##### Value Type:
string

***
#####`--rebuild-index`
##### Description: 
Same as --resync-blockchain, except it preserves the raw blockchain data rather than downloading a new copy.
##### Value Type:
none

***
#####`--resync-blockchain`
##### Description: 
Delete our copy of the blockchain at startup and download a fresh copy of the entire blockchain from the network.
##### Value Type:
none

***
#####`--p2p-port`
##### Description: 
Set network port to listen on.
##### Value Type:
integer

***
#####`--accept-incoming-connections`
##### Description: 
Set to false to reject incoming p2p connections and only establish outbound connections.
##### Value Type:
boolean
##### Default Value:
true

***
#####`--upnp`
##### Description: 
Enable UPNP.
##### Value Type:
boolean
##### Default Value:
true

***
#####`--max-connections`
##### Description: 
Set the maximum number of peers this node will accept at any one time.

***
#####`--total-bandwidth-limit`
##### Description: 
Limit total bandwidth to this many bytes per second.
##### Default Value:
1000000

***
#####`--min-delegate-connection-count`
##### Description: 
Override the default minimum connection count needed to produce a block.

***
#####`--clear-peer-database`
##### Description: 
Erase all information in the peer database.

***
#####`--connect-to`
##### Description: 
Set a remote host to connect to.

***
#####`--disable-default-peers`
##### Description: 
Disable automatic connection to default peers.
##### Value Type:
none

***
#####`--disable-peer-advertising`
##### Description: 
Don't let any peers know which other nodes we're connected to.
##### Value Type:
none

***
#####`--server`
##### Description: 
Enable JSON-RPC server.
##### Value Type:
none

***
#####`--daemon`
##### Description: 
Run in daemon mode with no CLI and start JSON-RPC server.
##### Value Type:
none

***
#####`--rpcuser`
##### Description: 
Set username for JSON-RPC.
##### Value Type:
string

***
#####`--rpcpassword`
##### Description: 
Set password for JSON-RPC.
##### Value Type:
string

***
#####`--rpcport`
##### Description: 
Set port to listen for JSON-RPC connections.
##### Value Type:
integer

***
#####`--httpendpoint`
##### Description: 
Set interface/port to listen for HTTP JSON-RPC connections.
##### Value Type:
string

***
#####`--httpport`
##### Description: 
Set port to listen for HTTP JSON-RPC connections.
##### Value Type:
integer

***
#####`--chain-server-port`
##### Description: 
Run a chain server on this port.
##### Value Type:
integer

***
#####`--input-log`
##### Description: 
Set log file with CLI commands to execute at startup.
##### Value Type:
string

***
#####`--log-commands`
##### Description: 
Log all command input and output.
##### Value Type:
none

***
#####`--ulog`
##### Description: 
Enable CLI user logging
##### Value Type:
boolean
##### Default Value:
true

***
#####`--growl`
##### Description: 
Send notifications about potential problems to Growl.
##### Value Type:
string
##### Default Value:
127.0.0.1

***
#####`--growl-password`
##### Description: 
Password for authenticating to a Growl server.
##### Value Type:
string

***
#####`--growl-identifier`
##### Description: 
A name displayed in growl messages to identify this bitshares_client instance.
##### Value Type:
string