**Usage**  
`Af2Application.onConnect = function(clientObj, [pN]) {`  
  `// insert code here to call methods that do authentication`  
  `// returning null puts client in a pending state`  
  `return null;`  
`};`  
(usage 2)  
`Af2Application.onConnect = function(clientObj, [pN]) {`  
  `// insert code here to call methods that do authentication`  
  `// accepts the connection`  
  `Af2Application.acceptConnection(clientObj);`  
`};`  
(usage 3)  
`Af2Application.onConnect = function(clientObj, [pN]) {`  
  `// insert code here to call methods that do authentication`  
  `// accepts the connection by returning true`  
  `return true;`  
`};`

**Parameters**  
`clientObj` - The client connecting to the application.  
`pN` - Optional parameter passed to the `Af2Application.onConnect` method. These parameters are passed from the client-side `Af2NetConnection.connect` method when a client connects to the application.

**Returns**  
The value you provide. If you return a Boolean value of `true`, the server accepts the connection; if the value is `false`, the server rejects the connection. If you return `null` or no return value, the server puts the client in a pending state and the client can’t receive or send messages. If the client is put in a pending state, you must call `Af2Application.acceptConnection` or `Af2Application.rejectConnection` at a later time to accept or reject the connection. For example, you can perform external authentication by making a `Af2NetConnection` call in your `Af2Application.onConnect` event handler to an application server, and having the reply handler call `Af2Application.acceptConnection` or `Af2Application.rejectConnection`, depending on the information received by the reply handler. You can also call `Af2pplication.acceptConnection` or `Af2Application.rejectConnection` inside the `Af2Application.onConnect` event handler. If you do, any value returned by the function is ignored.

**Note:** Returning 1 or 0 is not the same as returning `true` or `false`. The values `1` and `0` are treated the same as any other integers and do not accept or reject a connection.