**Usage**  
`v.play(object)`

**Parameters**  
`object` - What to play. If passed a `string` with an address, redirects data flow to particular address using ØMQ/Protobuf. If passed `boolean` with the value `false` - stops transmission.

**Description**  
Method; controls the array data flow of a video stream.

**Example**  
The following commands start/stop video data transmission.

`v.play('tcp://localhost:5514');`  
`v.play(false);`
