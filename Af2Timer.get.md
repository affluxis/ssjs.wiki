**Usage**  
`Af2Timer.get(name[, period])`

**Parameters**  
`name` - The name of the timer instance to return.   
`period` - An optional parameter to specify timer duration, in milliseconds. Default is 1,000 milliseconds or 1 second.

**Returns**  
A reference to a timer instance.

**Description**  
Method (static); returns a reference to a Af2Timer object. If the requested object is not found, a new instance is created.  

**Example**  
This example gets the timer `foo` and assigns it to the variable `timer`.  

`function onProcessCmd(cmd) {`  
  `var timer = Af2Timer.get('foo');`   
`}`  

The following example gets the timer `abc` with an optional parameter and assigns it to the variable `timer2`.

`function onProcess() {`  
  `var timer2 = Af2Timer.get('abc', 8 * 1000);`  
`}`

**See also**  
[Af2Timer.close](https://github.com/affluxis/af2_sscjs/wiki/Af2Stream.close)
