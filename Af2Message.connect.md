**Usage**  
`m.connect(object)`

**Parameters**  
`object` - How to connect. If passed a `string` with an address, redirects data flow to particular address using ØMQ/Protobuf. If passed `boolean` with the value `false` - drops connection.

**Description**  
Method; controls the messaging data flow.

**Example**  
The following commands start/stop data connection.

`m.connect('tcp://localhost:5514');`  
`m.connect(false);`
