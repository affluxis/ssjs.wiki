**Usage**  
`myFf.send(obj)`

**Parameters**  
`obj` - A ffmpeg command to execute or `false` to quit executing the current command.

**Description**  
Method; executes a method on a ffmpeg instance.

**Example**  
This example calls the `Af2Ffmpeg.send` method to execute the command.

`var myFf = Af2Ffmpeg.get('foo');`  
`myFf.send('-y -i /opt/video.mp4 /opt/out.mp4');`
