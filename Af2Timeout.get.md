**Usage**  
`Af2Timeout.get(name[, delay])`

**Parameters**  
`name` - The name of the timeout instance to return.   
`delay` - An optional parameter to specify timeout delay, in milliseconds. Default is 1,000 milliseconds or 1 second.

**Returns**  
A reference to a timeout instance.

**Description**  
Method (static); returns a reference to a Af2Timeout object. If the requested object is not found, a new instance is created.  

**Example**  
This example gets the timeout `foo` and assigns it to the variable `timeout`.  

`function onProcessCmd(cmd) {`  
  `var timeout = Af2Timeout.get('foo');`   
`}`  

The following example gets the timeout `abc` with an optional parameter and assigns it to the variable `timeout2`.

`function onProcess() {`  
  `var timeout2 = Af2Timeout.get('abc', 8 * 1000);`  
`}`

**See also**  
[Af2Timeout.stop](https://github.com/affluxis/ssjs/wiki/Af2Timeout.stop)
