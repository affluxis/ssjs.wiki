**Usage**  
`Af2Rtsp.get(uri)`

**Parameters**  
`uri` - The Unique Resource Identifier used to connect to an RTSP stream.  

**Returns**  
A reference to a RTSP stream instance.

**Description**  
Method (static); returns a reference to a Af2Rtsp object. If the requested object is not found, a new instance is created.  

**Example**  
This example gets the RTSP stream `foo` and assigns it to the variable `playStream`. It then calls the `Af2Rtsp.play` method from `playStream` to actually create a stream on a server.

`function onProcessCmd(cmd) {`  
  `var playStream = Af2Rtsp.get('rtsp://172.16.25.232/stream2)');`  
  `playStream.play('live');`  
`}`  

The following example gets the RTSP stream `abc` with optional username and password and assigns it to the variable `play2`.

`function onProcess() {`  
  `var play2 = Af2Rtsp.get('rtsp://username:password@172.16.25.232/stream2');`  
`}`

**See also**  
[Af2Rtsp.close](https://github.com/affluxis/af2_sscjs/wiki/Af2Rtsp.close)
