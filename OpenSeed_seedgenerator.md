This module is still under work and this document should be considered a living document that will change as the design changes.

The SeedGenerator is used for the creation, distribution, and validation of cryptographic keys used on OpenSeed.
At the present we use the same key generating algorithm for all keys with small changes in each. 

Functions:

* **generate_userid(name,passphrase,email)** : Used to create a uid for the users. This takes the place of the password and should be stored locally whenever possible.

* **generate_id(name,account,contactname,contactemail)** : Used for creating develop IDs and app IDs. This ID is considered "Private" and is used to encrypt / decrypt data that is meant to remain secure.

* **generate_publicid(id)**: Used to identify the developer and application to OpenSeed to know which encryption key to use.

* **generate_token(devpub,apppub,baseID,total,data)**: Used to create our nft implementation within OpenSeed and Steem.

* **store_onetime(thetype,register,validusers)**: [Needs to be renamed] Used to create and store onetime codes for chat and other secure communications. This should be used for things that are of the most secure nature. Money transfers, and the like.

* **update_key(thetype,register,validusers)**: This updates the keys of an already existing account. Useful if there are issues with security.
 