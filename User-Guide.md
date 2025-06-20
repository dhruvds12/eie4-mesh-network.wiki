This user guide is focused at end consumers not a developer guide. Please see readme in the component repositories for a more developer friendly setup guide. 

This guide assumes that the nodes have been configured and deployed for information regarding this see: [https://github.com/dhruvds12/eie4-mesh-network/blob/main/README.md](https://github.com/dhruvds12/eie4-mesh-network/blob/main/README.md).


***
## Install and Registration
This step requires a stable network connection, please complete ASAP. If registration is not complete you will not be able to send or receive user to user messages for security reasons. 

1. Install the app on an android device with SDK 24 or greater. 
2. Open the application and tap the profile button the top right
3. Enter your name and your phone number with country code
4. Press save

A video of the registration process can be found here: [https://dhruvds12.github.io/eie4-mesh-network/videos/registration_demo.mp4](https://dhruvds12.github.io/eie4-mesh-network/videos/registration_demo.mp4) 


https://github.com/user-attachments/assets/16e41149-a6af-48d2-8565-287d7514d9f5


## Establishing connection to a node

1. Open the Android app and tap the Connect button.
2. Grant all requested Bluetooth permissions to allow node discovery.
3. From the displayed list, select your mesh node’s identifier.
4. Confirm pairing; the app will display “Connected” once the link is established

A video of the node connection process can be found here: [https://dhruvds12.github.io/eie4-mesh-network/videos/ble_connection_demo.mp4](https://dhruvds12.github.io/eie4-mesh-network/videos/ble_connection_demo.mp4)

https://github.com/user-attachments/assets/9e77be08-34a4-4fa2-bb3a-1dadc96bc3bd



## Messaging

There are 3 options presented for messaging should you be connected to a node, if you did not create a user account then you will only be able use broadcasts and node to node. If you are an internet only user (ie not connected to a node) only user to user is available. 
### Broadcast
A message that is broadcast to all connected nodes. 

### Node to Node
Exchanges messages with a specific mesh node. Select an existing chat or tap the “+” icon to view nearby nodes.

### User to User
Directs messages to an individual user. You may:
*  Select from a list of recently contacted users.
*  Search by name to discover users currently within mesh range.

## End to end encryption 
1. In a User-to-User chat, toggle the Encrypt option to initiate a key exchange.
2. If the correspondent’s public key is not already cached, the exchange may require additionaltime.
3. While awaiting completion, you may continue sending unencrypted messages.
4. To verify exchange status, tap Encrypt again: if it switches to “Encrypted” without prompting, the key has been successfully established.

**Caveat**: The mesh environment is resource-constrained. Although encryption safeguards confidentiality, avoid transmitting extremely large or highly sensitive messages unless necessary.

A video of the encryption process can be found here: [https://dhruvds12.github.io/eie4-mesh-network/videos/encryption_demo.mp4](https://dhruvds12.github.io/eie4-mesh-network/videos/encryption_demo.mp4)


https://github.com/user-attachments/assets/e2064532-2106-497f-9543-e65a8fc87ec0



## Internet Messaging 
When any node in range has Internet access:
* Incoming messages from outside the mesh are delivered via the gateway.
* You may contact remote users over the global network.

For each chat, you can override the default route—mesh or gateway—via the chat settings. By
 default, the app chooses the routing method corresponding to the last received message.

## Disconnecting and Mobility 
1. To end your session tap disconnect in the app.
2. If registered the node will cache undelivered messages on your behalf. 
3. Upon connecting to a different node cache messages will be re routed automatically. This process can result in dropped packets as ACKs are not honored.
4. For relocation over 3 km it is suggested to check in at intermediate nodes to prevent message loss as the network will not recover messages if you have moved more than 5 hops (this is configurable and depends on the deployment settings)

