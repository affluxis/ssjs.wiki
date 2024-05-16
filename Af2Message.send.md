**Usage**  
`myMessage.send(pN)`

**Parameters**  
`pN` - Parameters of JavaScript string. These parameters are passed to the appropriate receiving handler using ØMQ/Protobuf.

**Description**  
Method; sends a message to the appropriate handler.

**Example**  
This example calls the `Af2SharedObject.send` method to execute the `doSomething` method in the client-side and passes `doSomething` the string 'this is a test'.

`var myShared = Af2SharedObject.get('foo', true);`  
`myShared.send('doSomething', 'this is a test');`

The following example is the client-side code that defines the `doSomething` method:

`connection = new Af2NetConnection();`  
`connection.connect('subdomain.domain.com/someApp');`  
`var x = Af2SharedObject.get('foo', true);`  
`x.connect(connection);`  
`x.onResult = function(info) {`  
  `// process the str`  
  `trace('method: ' + info.method);`  
  `trace('parameters: ' + info.parameters);`  
`};`
