**Usage**  
`Af2Application.disconnect(clientObj)`

**Parameters**  
`clientObj` - A client to disconnect. The object must be a Af2Client object from the `Af2Application.clients` object.

**Returns**  
Nothing.

**Description**  
Method; accepts the connection call from a client to the server. The `Af2Application.onConnect` event handler is invoked on the server side to notify a script when `Af2NetConnection.connect` is called from the client side. You can use the `Af2Application.acceptConnection` method inside an `Af2Application.onConnect` event handler to accept a connection from a client. You can use the `Af2Application.acceptConnection` method outside an `Af2Application.onConnect` event handler to accept a client connection that had been placed in a pending state (for example, to verify a user
name and password).

**Example**  
The following example uses the `Af2Application.acceptConnection` method to accept the connection from client1:

`Af2Application.onConnect = function(client1) {`  
  `// insert code here`  
  `Af2Application.acceptConnection(client1);`  
  `client1.call('welcome');`  
`};`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)