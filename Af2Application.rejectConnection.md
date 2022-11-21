**Usage**  
`Af2Application.rejectConnection(clientObj, errObj)`

**Parameters**  
`clientObj` - A client to reject.  
`errObj` - An object of any type that is sent to the client, explaining the reason for rejection. The `errObj` object is available in client-side scripts as the `application` property of the information object that is passed to the `Af2Application.onStatus` call when the connection is rejected.

**Returns**  
Nothing.

**Description**  
Method; rejects the connection call from a client to the server. The `Af2Application.onConnect` event handler notifies a script when a new client is connecting. In the function assigned to `Af2Application.onConnect`, you can either accept or reject the connection. You can also define a function for `Af2Application.onConnect` that calls an application server for authentication. In that case, an application could call `Af2Application.rejectConnection` from the application server’s response callback to disconnect the client from the server.

**Example**  
In the following example, the client specified by `client1` is rejected and provided with the error message contained in `err.message`. The message 'Too many connections' appears on the server side.

`function onConnect(client1) {`  
  `// insert code here`  
  `var err = new Object();`  
  `err.message = 'Too many connections';`  
  `Af2Application.rejectConnection(client1, err);`  
`}`

The following code should appear on the client side:

`clientConn.onStatus = function(info) {`  
  `if(info.code === 'Af2NetConnection.Connect.Rejected') {`  
    `trace(info.application.message);`  
    `// this sends the message`  
    `// 'Too many connections' to the Output window`  
    `// on the client side`  
  `}`  
`};`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)