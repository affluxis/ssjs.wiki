**Usage**  
`Af2FFmpeg.get(name)`

**Parameters**  
`name` - Name of the ffmpeg object instance to return.  

**Returns**  
A reference to a ffmpeg object instance.

**Description**  
Static method; returns a reference to a ffmpeg object instance. To perform any operation on a ffmpeg object, the server-side script must get a reference to the named ffmpeg object using the `Af2FFmpeg.get` method. If the object requested is not found, a new instance is created. ffmpeg objects are scoped to the name space of the application instance and are identified by a string name.

**Example**  
This example creates a ffmpeg object named `foo` inside the function `onProcessCmd`.

`function onProcessCmd(cmd) {`  
  `// insert code here`  
  `var ffObj = Af2FFmpeg.get('foo');`  
  `ffObj.send('-y -i /opt/vid4k.mp4 /opt/out4k.mp4');`  
`}`

**See also**  
[Af2SharedObject.close](https://github.com/affluxis/af2_sscjs/wiki/Af2SharedObject.close)
