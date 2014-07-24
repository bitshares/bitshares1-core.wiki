## BitShares Toolkit

***

### `config.hpp`
Go through all parameters, including but not limited to:
* Change `BTS_BLOCKCHAIN_VERSION`
* Change `BTS_NETWORK_DEFAULT_P2P_PORT`
* check fees are reasonable on all operations
* base asset symbol, name, description
* address prefix

### `genesis.json`
* See [[Creating a New Genesis State]]
* Update timestamp
* Initial delegates
* Initial Market Assets

### `client.cpp`
* Decrease logging verbosity

### Build Environment
* Update constants in various `CMakeLists.txt` files
  * Update genesis file in `libraries/blockchain/CMakeLists.txt`

### Testing
* Run and fix all unit tests
  * You should only have to modify strings related to something you changed above

## Web Wallet
* Remove 'Test Network' string from login page

## Qt Wallet

***
* Check the address prefix in `qt_wallet` `CMakeFiles.txt`
* `QCoreApplication::setOrganizationName( "BitShares" );`
* `QCoreApplication::setOrganizationDomain( "bitshares.org" );`


