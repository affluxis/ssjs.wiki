**Usage**  
`s.record(flag)`

**Parameters**  
`flag` - an indicator whether to record (blank) or stop recording (false) a stream on the server-side.

**Returns**  
A Boolean value: `true` if the `Af2NetStream.record` call is accepted by the server; `false` otherwise. The `Af2NetStream.record` method can fail if the server fails to find the stream or if an error occurs.

**Description**  
Method; controls the recording state of the stream on the server-side.

**Example**  
The following commands starts and stops recording a stream.

`s.record();`  
`s.record(false);`
