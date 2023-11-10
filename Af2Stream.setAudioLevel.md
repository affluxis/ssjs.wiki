**Usage**  
`Af2Stream.setAudioLevel(level[, names])`

**Parameters**  
`level` - Output audio level for a server-sie stream. Valid values range from 0 to 100. Default value is 100.     
`names` - An optional parameter to specify the list of streams currently appended to the server-side stream. If omitted then output audio level would be applied to all appended streams, otherwise only specified appended streams would be affected.  

**Description**  
Method; applies appropriate output audio level to all attached streams to a server-side stream. Optional list of attached streams is in a regular JavaScript Array list format - `["stream1"]` or `["stream1", "stream2"]`.  

**Example**  
This example sets the output audio level of all streams attached to a server-side stream to 30.  

`function onProcessCmd(cmd) {`  
  `s.setAudioLevel(30);`   
`}`  

The following example sets the output audio level for 3 specific streams attached to a server-side stream to 45.   

`function onProcess() {`    
  `s.setAudioLevel(45, ["stream1", "stream2", "stream3"]);`  
`}`

**See also**  
[Af2Stream.setVideo](https://github.com/affluxis/af2_sscjs/wiki/Af2Strteam.setVideo)
