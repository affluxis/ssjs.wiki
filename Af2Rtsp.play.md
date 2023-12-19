**Usage**  
`r.play(name)`

**Parameters**  
`name` - The name of the RTSP stream to be created on the server-side.  

**Description**  
Method; creates a RTSP stream from an IP camera or any alligible media source on the server-side.  

**Example**  
The following command creates a RTSP stream on the server-side.  

`war r = Af2Rtsp.get('abc');`  
`r.play('live');`  

**See also**  
[Af2Rtsp.close](https://github.com/affluxis/af2_sscjs/wiki/Af2Rtsp.close)
