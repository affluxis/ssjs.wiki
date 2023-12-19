**Usage**  
`r.play(name)`

**Parameters**  
`name` - The name of the RTSP stream to be created on the server-side.  

**Description**  
Method; creates a RTSP stream from an IP camera or any eligible media source on the server-side.  

**Example**  
The following command creates a RTSP stream on the server-side.  

`var r = Af2Rtsp.get('rtsp://172.16.25.232/stream2');`  
`r.play('live');`  

**See also**  
[Af2Rtsp.close](https://github.com/affluxis/af2_sscjs/wiki/Af2Rtsp.close)
