**Usage**  
`Af2Application.clients`

**Description**  
Property (read-only); an object containing all the rtmp/webrtc clients currently connected to the application instance. The object is a regular JavaScript object. Each element in the object is a reference to a Client object instance, and you can use the `Object.keys(Af2Application.clients).length` property to determine the number of users connected to the application instance. You can use the array access operator (`[]`) with the Af2Application.clients property to access elements in the object by id. The object used for the `clients` property is an object and it acts the same. You can use the following syntax to iterate through the object:

`for(var i in Af2Application.clients) {`  
  `// insert code here`  
`}`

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