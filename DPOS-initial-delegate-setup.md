This guide is for coming online as an initial delegate for the XT dry run test network. It assumes you are using a UNIX-based system.

#### Download and build the client.

Ubuntu: https://github.com/BitShares/bitshares_toolkit/blob/master/BUILD_UBUNTU.md

OSX: https://github.com/BitShares/bitshares_toolkit/blob/master/BUILD_OSX.md

#### Wipe your old data-dir

Ubuntu: `rm -r ~/.BitSharesXTS`

OSX: `rm -r ~/Library/Application\ Support/BitSharesXTS`

#### Run the client with `screen` and `gdb`

Ubuntu

    sudo apt-get install gdb
    cd ~/bitshares_toolkit/programs/client
    screen -S delegate
    gdb ./bitshares_client
    > run

OSX:

    cd ~/bitshares_toolkit/programs/client
    screen -S delegate
    lldb ./bitshares_client
    > run


After you follow the rest of the guide, detach the process with:

    ctrl+a d

Next time you want to re-attach, use:

    screen -r delegate


#### Bring your delegate online

Create a wallet and import your keys:

    (wallet closed) >>> wallet_create mywallet
    passphrase:
    passphrase (verify):
    OK
    
    mywallet (unlocked) >>> unlock 999999
    passphrase:
    OK

    mywallet (unlocked) >>> wallet_import_private_key 5KdeCK6PcFuZqh9XBPBN2tYG2MsgXpYXG3vzPhLK1VA8ye6Ptwf
    OK
    
(repeat for each key - some will fail as we did not include all 5 for everyone)

    mywallet (unlocked) >>> wallet_rescan_blockchain
    ...
    Scan complete.
    OK

Check:

    mywallet (unlocked) >>> wallet_list_my_accounts
    NAME                     BALANCE                  KEY                                                             REGISTERED            TRUST LEVEL
    delegate27 (delegate)    0.000000 XTS             XTS76cg4RRmhS6vQR3CFPVGsjpcZaYyogak14v56VWewQThyZ31Qh           2014-06-01T00:00:00   0

    mywallet (unlocked) >>> wallet_get_account delegate27
    ...
    "delegate_info": {
        "votes_for": 91564354875,
        "votes_against": 0,
        "blocks_produced": 0,
        "blocks_missed": 46,
        "pay_balance": 0,
        "next_secret_hash": "0000000000000000000000000000000000000000",
        "last_block_num_produced": 4294967295
    },


Some while later (max 50 minutes), you should see your "blocks produced" go up.

If you want to stay voted in, you should probably [create a new delegate](https://github.com/BitShares/bitshares_toolkit/wiki/DPOS-Registering-Names-And-Delegates) to campaign as, as a nameless initial delegate is unlikely to stay a delegate for long.

#### Why am I not producing blocks?
* register a name as delegate on the blockchain
* to be approved/votes and be within the top 101 delegates
* more than 5 connections
* blockproduction enabled
* wallet unlocked

#### Connectivity
```
network_set_advanced_node_parameters {"desired_number_of_connections":50,  "maximum_number_of_connections": 100}
```

This will maximize your connectivity.