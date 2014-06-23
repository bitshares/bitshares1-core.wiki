## Create a wallet if you don't have one yet

`wallet_create mywallet`

`wallet_unlock 999999`

## Create an unlisted account

#####`wallet_account_create <account_name>`

Example: 

`wallet_account_create user123`

This will create a local account with the name user123.

From here on `account_name` will be an existing unlisted account, you will need to create a local account to continue.

## How to register as a non-delegate

#####`wallet_account_register <account_name> <pay_from_account>`

`account_name` is the name you want to register yourself as, this has to be the same as your local account name and it has to be unique.

`pay_from_account` is the account you want to pay the registration fee from.

Create a local account first.

Example: 

`wallet_account_register user123 user123`

Registers the local account user123, pays the fee from the local account name user123

## How to register as a delegate

#####`wallet_account_register <account_name> <pay_from_account> null <pay_rate>`

Example:

`wallet_account_register user123 user123 null 50`

This will update the account user123, registers it as a delegate and pays the fee for the registration from the account user123.

The `pay_rate` argument is a value between 0 and 100 which specifies what percent of transaction fees are kept by the delegate. `100 - pay_rate` percent of the fees will be destroyed to decrease the total supply.


## Enable delegate block production

Wait until your registration confirms, then:

`wallet_enable_delegate_block_production user123 true`

## That's it! You are registered as a delegate and producing blocks.


***


## Command explanation

#####`wallet_account_register <account_name> <pay_from_account> <public_data> <pay_rate>`

#####`wallet_account_update_registration <account_name> <pay_from_account> <public_data>`

Both commands take the same input, use `wallet_account_register` if you need to register your name (it has to be unique and an existing local account in this case) and use `wallet_account_update_registration` if your name is already registered but you want to update it.

#####`account_name`
* Input type: Account name
* Explanation: Has to be unique and an existing local account when using `wallet_account_register` and you have to have the private key for it when using `wallet_account_update_registration`
 
#####`pay_from_account`
* Input type: Account name
* Explanation: The account from which you will pay your name/delegate registration fee.

#####`public_data`
* Input type: JSON
* Default input: `null`
* Explanation: Data stored in the blockchain attached to your account. Put `null` or nothing (only if you skip the as_delegate_argument too) here if you don't want to input anything.

#####`pay_rate`
* Input type: Boolean (true/false)
* Default input: `255` 
* Explanation: Any value between 0 and 100 will register you as a delegate with the given percent pay rate. Any value between 100 and 255 (8-bit negative 1) will register you as a non-delegate.