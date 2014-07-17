### config.hpp  parameters
Go through all parameters, including but not limited to:
* BTS_BLOCKCHAIN_VERSION
* BTS_NETWORK_DEFAULT_P2P_PORT
* check fees are reasonable on all operations
* address_prefix

## genesis block 
* See [[Creating a New Genesis State]]
* Update genesis block timestamp
* Initial delegates
* Initial Market Assets

## code changes
Decrease logging verbosity
Update constants in various CMakeLists.txt files

## Qt wallet changes
QCoreApplication::setOrganizationName( "BitShares" );
QCoreApplication::setOrganizationDomain( "bitshares.org" );

## update unit tests so they pass - you should only have to modify strings related to something you changed above

