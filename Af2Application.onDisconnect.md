**Usage**  
`Af2Application.onDisconnect = function(clientObj) {`  
  `// insert code here`  
`};`

**Parameters**  
`clientObj` - A client disconnecting from the application instance.

**Description**  
Event handler; invoked when a client disconnects from the application instance. You can use this event handler to flush any client state information or to notify other users of this event. This event handler is optional.

**Example**  
This example uses an anonymous function and assigns it to the `Af2Application.onDisconnect` event handler:

`// This code should be placed in the global scope.`  
`Af2Application.onDisconnect = function(client) {  `  
  `// Do all the client-specific disconnect logic...  `  
  `// insert code here  `  
  `trace('user disconnected');  `  
`};`
