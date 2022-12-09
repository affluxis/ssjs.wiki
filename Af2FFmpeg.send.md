**Usage**  
`myFf.send(obj[, mode])`

**Parameters**  
`obj` - A ffmpeg command to execute or `false` to quit executing the current command.  
`mode` - An optional mode selector of boolean type. When passed `true` displays information output. Default is `false` displays debug output.

**Description**  
Method; executes a method on a ffmpeg instance.

**Example**  
This example calls the `Af2Ffmpeg.send` method to execute the command.

`var myFf = Af2Ffmpeg.get('foo');`  
`myFf.send('-y -i /opt/video.mp4 /opt/out.mp4');`
