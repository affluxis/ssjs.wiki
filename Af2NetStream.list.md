**Usage**  
`Af2NetStream.list()`

**Description**  
Method; returns an object containing all the server-side streams in the application instance. The object is a regular JavaScript object. Each object contains the following proprties:

- `name`, the name of the stream in the application instance.  
- `info`, extra status information if any.  
- `audioCodec`, the source audio codec.  
- `videoCodec`, the source video codec.

**Example**  
This example uses a `for` loop to iterate through each member of the `Af2NetStream.list()` object:

`var lst = Af2NetStream.list();`  
`for (var i in lst) {`  
  `trace(i + ':' + lst[i].name);`  
`}`
