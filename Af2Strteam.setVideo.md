**Usage**  
`Af2Stream.setVideo(on/off)`

**Parameters**  
`on/off` - A boolean switch to show/hide output video for the attached steram(s). Default value is `true`.     

**Description**  
Method; turns on/off output video(s) to all or appropriate attached streams to a server-side stream. Optional list of attached streams is in a regular JavaScript Array list format - `["stream1"]` or `["stream1", "stream2"]`.  

**Example**  
This example switches off output video for all streams attached to a server-side steram.

`function onProcessCmd(cmd) {`  
  `s.setVideo(false);`   
`}`  

The following example switches on output video for 3 specific streams attached to a server-side stream.   

`function onProcess() {`    
  `s.setVideo(true, ["stream1", "stream2", "stream3"]);`  
`}`

**See also**  
[Af2Stream.setAudioLevel](https://github.com/affluxis/af2_sscjs/wiki/Af2Stream.setAudioLevel)
