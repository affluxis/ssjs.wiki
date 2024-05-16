**Usage**  
`Af2Video.get(name)`

**Parameters**  
`name` - The name of the video instance to return.   

**Returns**  
A reference to a video instance.

**Description**  
Method (static); returns a reference to a Af2Video object. If the requested object is not found, a new instance is created.

**Example**  
This example gets the incoming audio/video stream `foo` in an application instance and assigns it to the variable `myVideo`. It then calls the `Af2Video.play` method from `myVideo`.

`function onProcessCmd(cmd) {`  
  `var myVideo = Af2Video.get('foo');`  
  `myVideo.play(address);`  
`}`  
