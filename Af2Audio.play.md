**Usage**  
`a.play(object)`

**Parameters**  
`object` - What to play. If passed a `string` with an address, redirects data flow to particular address using ØMQ/Protobuf. If passed `boolean` with the value `false` - stops transmission.

**Description**  
Method; controls the array data flow of an audio stream.

**Example**  
The following commands start/stop audio data transmission.

`a.play('tcp://localhost:5514');`  
`a.play(false);`
