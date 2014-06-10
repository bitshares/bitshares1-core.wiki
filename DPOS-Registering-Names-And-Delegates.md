## How to get an account/register your name

`wallet_account_register <account_name> <pay_from_account> <public_data> <as_delegate>`

account_name is your account name, it has to be unique. Input: Account name
pay_from_account is the account name with which you want to pay your registration fee. Input: Account name
public_data is information about your account. Input: JSON data
as_delegate register as a delegate, this is expensive and should be false in most cases. Input: true/false

Examples:

`wallet_account_register mauritso mauritso`
Registers the account mauritso, pays the fee from the local account name mauritso

`wallet_account_register mauritso mauritso null false`
Registers the account mauritso, pays the fee from the local account name mauritso, this is the same as above because null and false are the default values of `public_data` and `as_delegate`

`wallet_account_register mauritso mauritso null true
Registers the account mauritso, pays the fee from the local account name mauritso and registers as a delegate.

## How to register as a delegate

### If you already have an account/registered your name:

`wallet_account_update_registration mauritso mauritso null true`

This will update the account mauritso, registers it as a delegate and pays the fee for the registration from the account mauritso.

### If you don't already have an account/registered your name:

`wallet_account_register mauritso mauritso null true`

This will register the name mauritso, pay the fee for the registration from the local account mauritso and it will register mauritso as a delegate

wallet_account_register <account_name> <pay_from_account> <public_data> <as_delegate>
wallet_account_update_registration <account_name> <pay_from_account> <public_data> <as_delegate>

account_name, input type: Account name
pay_from_account, input type: Account name, Explanation: the account from which you will pay your name/delegate registration fee.
public_data, input type: JSON, Explanation: data stored in the blockchain attached to your account. Default input `null`. Put `null` or nothing (only if you skip the as_delegate_argument too) here if you don't want to input anything.
as_delegate, input type: Boolean (true/false)


