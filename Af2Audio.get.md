**Usage**  
`Af2Audio.get(name)`

**Parameters**  
`name` - The name of the audio instance to return.   

**Returns**  
A reference to an audio instance.

**Description**  
Method (static); returns a reference to a Af2Audio object. If the requested object is not found, a new instance is created.

**Example**  
This example gets the incoming audio/video stream `foo` in an application instance and assigns it to the variable `myAudio`. It then calls the `Af2Audio.play` method from `myAudio`.

`function onProcessCmd(cmd) {`  
  `var myAudio = Af2Audio.get('foo');`  
  `myStream.play(address);`  
`}`  
