# Chat Module

*Please refer to the the modules page for any definitions used in this document that may not be clear.*

OpenSeed-chat is a lowest common denominator encrypted chat service for individuals and groups using the OpenSeed hierarchical security setup.  

## Current implementation:

The chat module was designed with applications and games in mind where in these systems would control the flow of the chat based on the needs of the application and using the applications built in timing. Thus a application dependent on chat may query the server every second where an app that is less dependent may decrease the update requests for bandwidth or other issues. 

* P2P chat: The standard chat model within OpenSeed. Users have consented to the connection an have shared (via OpenSeed) the encryption key. No users can be added to this chat and will continue to be valid as long as the users of the chat retain the key. 

* Group chat: Group chats come in two modes, an open mode where any user can join the chat as long as they are authenticated, and private groups whose list is controlled by the creator of the group. 

### Using OpenSeed-chat:

This module requires an active developer, application, and valid user account on OpenSeed to complete the transaction. 

A chat session works in this order.

1. User initiates a chat with another user via request. If the request has be accepted the two are now able to chat.

2. The User is now "linked" with the other User and can starts chats with them at any time. If a chat room has not been created for them a new room is created with a new encryption key.

3. The users can now chat using this key.

If one of the users removes their consent from the chat the link is broken and chatting between the users isn't allowed until the link is re-established.

NOTE: We will assume you have your accounts in order for the next section. 

### POST method




 
