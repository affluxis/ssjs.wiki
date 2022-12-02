**Usage**  
`Af2FFprobe.get(name)`

**Parameters**  
`name` - Name of the ffprobe object instance to return.  

**Returns**  
A reference to a ffprobe object instance.

**Description**  
Static method; returns a reference to a ffprobe object instance. To perform any operation on a ffprobe object, the server-side script must get a reference to the named ffprobe object using the `Af2FFprobe.get` method. If the object requested is not found, a new instance is created. ffprobe objects are scoped to the name space of the application instance and are identified by a string name.

**Example**  
This example creates a ffprobe object named `foo` inside the function `onProcessCmd`.

`function onProcessCmd(cmd) {`  
  `// insert code here`  
  `var ffObj = Af2FFprobe.get('foo');`  
  `ffObj.send('-i /opt/vid4k.mp4');`  
`}`

**See also**  
[Af2SharedObject.close](https://github.com/affluxis/af2_sscjs/wiki/Af2SharedObject.close)
