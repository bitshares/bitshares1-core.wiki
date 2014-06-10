## Create a local account

#####`wallet_account_create <account_name>`

Example: 

`wallet_account_create user123`

This will create a local account with the name user123.

From here on `account_name` will be an existing local account, you will need to create a local account to continue.

## How to get an account/register your name

#####`wallet_account_register <account_name> <pay_from_account>`

`account_name` is the name you want to register yourself as, this has to be the same as your local account name and it has to be unique.

`pay_from_account` is the account you want to pay the registration fee from.

Create a local account first.

Example: 

`wallet_account_register user123 user123`

Registers the local account user123, pays the fee from the local account name user123

## How to register as a delegate

#### If you already have an account/registered your name:

#####`wallet_account_update_registration <account_name> <pay_from_account> null true`

Example:

`wallet_account_update_registration user123 user123 null true`

This will update the account user123, registers it as a delegate and pays the fee for the registration from the account user123.

####If you don't already have an account/registered your name:

##### `wallet_account_register <account_name> <pay_from_account> null true`

Create a local account first.

Example:

`wallet_account_register user123 user123 null true`

This will register the local account user123, pay the fee for the registration from the local account user123 and it will register user123 as a delegate

## Command explanation

#####`wallet_account_register <account_name> <pay_from_account> <public_data> <as_delegate>`

#####`wallet_account_update_registration <account_name> <pay_from_account> <public_data> <as_delegate>`

Both commands take the same input, use `wallet_account_register` if you need to register your name (it has to be unique and an existing local account in this case) and use `wallet_account_update_registration` if your name is already registered but you want to update it.

#####`account_name`
* input type: Account name
* Explanation: Has to be unique and an existing local account when using `wallet_account_register` and you have to have the private key for it when using `wallet_account_update_registration`
 
#####`pay_from_account`
* input type: Account name
* Explanation: The account from which you will pay your name/delegate registration fee.

#####`public_data`
* input type: JSON
* Default input: `null`
* Explanation: Data stored in the blockchain attached to your account. Put `null` or nothing (only if you skip the as_delegate_argument too) here if you don't want to input anything.

#####`as_delegate`
* input type: Boolean (true/false)
* Default input: `false` 
* Explanation: Do you want to register as a delegate? Put true if you want to register as a delegate (Expensive), false of nothing if you don't. 