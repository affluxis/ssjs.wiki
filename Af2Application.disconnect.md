**Usage**  
`Af2Application.disconnect(clientObj)`

**Parameters**  
`clientObj` - A client to disconnect. The object must be a Af2Client object from the `Af2Application.clients` object.

**Returns**  
Nothing.

**Description**  
Method; causes the server to terminate a client connection to the application instance. When this method is called, `Af2NetConnection.onStatus` is invoked on the client side with a status message of `Af2NetConnection.Connection.Closed`. The `Af2Application.onDisconnect` method is also invoked.

**Example**  
This example calls the `Af2Application.disconnect` method to disconnect all users of an application instance:

`function disconnectAll() {`  
  `for (var i in Af2Application.clients) {`  
    `Af2Application.disconnect(Af2Application.clients[i]);`  
  `}`  
`}`
