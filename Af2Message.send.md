**Usage**  
`myMessage.send(pN)`

**Parameters**  
`pN` - Parameters of JavaScript string. These parameters are passed to the appropriate receiving handler using ØMQ/Protobuf.

**Description**  
Method; sends a message to the appropriate handler.

**Example**  
This example calls the `Af2Message.send` method to send parameters to the receiving handler.

`var myMessage = Af2Message.get('foo');`  
`myMessage.send('this is a test');`
