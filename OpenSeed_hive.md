The Steem get functions are designed to retrieve or "get" data from steem. Below are the current functions available. *Note: steem functions are mixed into other files so one of the current tasks is consolidating all functions into logical groupings*

* **get_post(author,permlink)** : Gets post info

* **get_account(account)** : get account utilizes the steem_python get_account but only returns the profile information of the account. This is useful when you don't need EVERYTHING connected to the account.

* **get_full_account(account)** : Same as above, except it returns all info on the account.

* **get_connections(account)** : Get connections is a combination of both get_followers and get_following which combines their output into a list that only contains those the user is both following and being followed by the other.

