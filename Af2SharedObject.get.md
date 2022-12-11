**Usage**  
`Af2SharedObject.get(name[, boolPersist])`

**Parameters**  
`name` - Name of the shared object instance to return.  
`boolPersist` - A Boolean value: `true` for a persistent shared object; `false` for a nonpersistent shared object. If no value is specified, the default value is `false`.

**Returns**  
A reference to a shared object instance.

**Description**  
Static method; returns a reference to a shared object instance. To perform any operation on a shared object, the server-side script must get a reference to the named shared object using the `Af2SharedObject.get` method. If the object requested is not found, a new instance is created. There are two types of shared objects, persistent and nonpersistent, and they are in separate name spaces. Shared objects are scoped to the name space of the application instance and are identified by a string name.

**Example**  
This example creates a shared object named `foo` inside the function `onProcessCmd`. The function is passed a parameter, `cmd`, that is assigned to a property in the shared object.

`function onProcessCmd(cmd) {`  
  `// insert code here`  
  `var shObj = Af2SharedObject.get("foo", true);`  
  `propName = cmd.name;`  
  `shObj.getProperty(propName, cmd.newAddress);`  
`}`

**See also**  
[Af2SharedObject.close](https://github.com/affluxis/af2_sscjs/wiki/Af2SharedObject.close), [Af2SharedObject.onSync](https://github.com/affluxis/af2_sscjs/wiki/Af2SharedObject.onSync)
