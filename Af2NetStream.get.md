**Usage**  
`Af2NetStream.get(name)`

**Parameters**  
`name` - The name of the stream instance to return.

**Returns**  
A reference to a stream instance.

**Description**  
Method (static); returns a reference to a Af2NetStream object.

**Example**  
This example gets the stream `foo` and assigns it to the variable `playStream`. It then calls the `Af2NetStream.record` method from `playStream`.

`function onProcessCmd(cmd) {`  
  `var playStream = Af2NetStream.get('foo');`  
  `playStream.record();`  
`}`

**See also**  
[Af2NetStream.record](https://github.com/affluxis/af2_sscjs/wiki/Af2NetStream.record)
