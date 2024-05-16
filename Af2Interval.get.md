**Usage**  
`Af2Interval.get(name[, period])`

**Parameters**  
`name` - The name of the interval instance to return.   
`period` - An optional parameter to specify interval duration, in milliseconds. Default is 1,000 milliseconds or 1 second.

**Returns**  
A reference to an interval instance.

**Description**  
Method (static); returns a reference to a Af2Interval object. If the requested object is not found, a new instance is created.  

**Example**  
This example gets the interval `foo` and assigns it to the variable `interval`.  

`function onProcessCmd(cmd) {`  
  `var interval = Af2Interval.get('foo');`   
`}`  

The following example gets the interval `abc` with an optional parameter and assigns it to the variable `interval2`.

`function onProcess() {`  
  `var interval2 = Af2Interval.get('abc', 8 * 1000);`  
`}`

**See also**  
[Af2Interval.stop](https://github.com/affluxis/ssjs/wiki/Af2Interval.stop)
