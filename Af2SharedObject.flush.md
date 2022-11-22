**Usage**  
`mySo.flush()`

**Returns**  
A Boolean value of `true` if successful, `false` otherwise.

**Description**  
Method; causes the server to save the current state of the shared object instance. The shared object must have been created with the persistence option.

**Example**  
The following example places a reference to the shared object `foo` in the variable `myShared` and then saves the shared object by calling `myShared.flush()`.

`var myShared = Af2SharedObject.get('foo', true);`  
`myShared.flush();`
