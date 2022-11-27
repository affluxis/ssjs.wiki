**Usage**  
`myFf.send(obj)`

**Parameters**  
`obj` - A ffprobe command to execute or `false` to quit executing the current command.

**Description**  
Method; executes a method on a ffprobe instance.

**Example**  
This example calls the `Af2Ffprobe.send` method to execute the command.

`var myFf = Af2Ffprobe.get('foo');`  
`myFf.send('-i /opt/video.mp4');`
