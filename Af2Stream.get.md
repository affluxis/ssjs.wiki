**Usage**  
`Af2Stream.get(name[, pN])`

**Parameters**  
`name` - The name of the stream instance to return.   
`pN` - An optional parameter to specify additional properties for a server-side stream.

**Returns**  
A reference to a stream instance.

**Description**  
Method (static); returns a reference to a Af2Stream object. If the requested object is not found, a new instance is created. Optional parameters include the following properties: `fps` - target frames per second (integer, default value: 30); `bitrate` - target bytes per second (integer, default value: 62,500); `height` - target video height (integer, default value: 720); `width` - target video width (integer, default value: 1,280).

**Example**  
This example gets the stream `foo` and assigns it to the variable `playStream`. It then calls the `Af2Stream.play` method from `playStream`.

`function onProcessCmd(cmd) {`  
  `var playStream = Af2Stream.get('foo');`  
  `playStream.play('live');`  
`}`  

The following example gets the stream `abc` with optional parameters and assigns it to the variable `play2`.

`function onProcess() {`  
  `var play2 = Af2Stream.get('abc', { fps: 60, bitrate: 125000, height: 640, width: 480 });`  
`}`

**See also**  
[Af2Stream.close](https://github.com/affluxis/af2_sscjs/wiki/Af2Stream.close)
