
OpenSeed is broken up into module from the generic (put data, get data) to the specific Chat, Music, Images. Each with the idea of having public,private,and semi private functions to best serve the user. 

**Public** This data is stored on a publicly accessible database or blockchain. Any application can access and read this data but only the originator can edit it. This would be useful for long form data that doesn't contain sensitive information, but needs to be stored in a long term way.

**Private** This data is stored and encrypted using 3 separate encryption keys based on developer,app,and user. This data can be set to synchronized between servers or stored on a single server for extra security. (This would be useful for sensitive information like admin accounts, key storage) 

**Semi-Private** This data is encrypted using only the users encryption key and by default synchronized between servers. This would be used for user logins and other data that needs to be known throughout the network but doesn't need to be public. 

Of course there are functions and services that break this mold a bit. The Chat interface would have the ability to be Public or Private based not on whether others can read the chat (they cant) but that it would follow the login from app to app (Public) or be locked to a single app (Private). Similarly, Data files such as Music and Images are considered Public and synchronized by default however; Images can be set private if they are connected to a chat room or designated by the app as needing to be private.

---

Each module returns data in a json formatted reply and sent to the server the same way. Regardless to whether this data is Private,Public, or Semi-Private the data is sent using encapsulated encryption and decrypted on the server for storage (or not as the case may be).

---

Current Modules

* Steem_get
* Steem_submit
* OpenSeed_Music
* OpenSeed_Chat
* Account (needs to be renamed)
* Verify (also needs to be renamed)

New Modules

* DAM (Digital Asset Management) 
* Web Console

Modules currently being rewritten

* Seed_generator: Encryption and database sync
* OpenSeed_Synchronizer
* Setup: For easy roll-out of new servers

Modules in planning

* General file upload
* OpenSeed - Resource Credits 
 