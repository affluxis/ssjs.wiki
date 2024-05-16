**Usage**  
`Af2Message.get(name)`

**Parameters**  
`name` - The name of the message instance to return.   

**Returns**  
A reference to a message instance.

**Description**  
Method (static); returns a reference to a Af2Message object. If the requested object is not found, a new instance is created.

**Example**  
This example creates a message named `foo` in an application instance and assigns it to the variable `myMessage`. It then calls the `Af2Message.connect` method from `myMessage`.

`function onProcessCmd(cmd) {`  
  `var myMessage = Af2Message.get('foo');`  
  `myMessage.play(address);`  
`}`  
