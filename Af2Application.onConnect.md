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

**Description**  
Event handler; invoked on the server side when `Af2NetConnection.connect` is called from the client side and a client attempts to connect to an application instance. You can define a function for the `Af2Application.onConnect` event handler. If you don’t define a function, connections are accepted by default. If the server accepts the new connection, the `Af2Aapplication.clients` object is updated. You can use the `Af2Application.onConnect` event in server-side scripts to perform authentication. All the information required for authentication should be sent to the server by the client as parameters (`pN`) that you define. If there are several simultaneous connection requests for an application, the server serializes the requests so there is only one `Af2Application.onConnect` handler executing at a time. It is a good idea to write code for the `Af2Application.onConnect` function that executes quickly to prevent a long connect time for clients.

**Example**  
This example verifies that the user has sent the password “XXXX”. If the password is sent, the user can complete the connection. In this case, the user
can create or write to streams and shared objects in the user’s own directory and can read or view any shared object or stream in this application instance.

`// This code should be placed in the global scope`  
`Af2Application.onConnect = function(newClient, parameters) {`  
  `// Do all the application-specific connect logic`  
  `if(parameters.password === 'XXXX') {`  
    `this.acceptConnection(newClient);`  
  `}`  
  `var err = new Object();`  
  `err.message = 'Invalid password';`  
  `this.rejectConnection(newClient, err);`  
`};`

If the password is incorrect, the user is rejected and an information object with a `message` property set to “Invalid password” is returned to the client side. The object is assigned to `infoObject.application`. To access the `message` property, use the following code on the client side:

`// JavaScript`

`ClientCom.onStatus = function(info) {`  
  `trace(info.application.message);`  
  `// it will print "Invalid password"`  
  `// in the Output window on the client side`  
`};`

**See also**  
[Af2Application.acceptConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.acceptConnection), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)