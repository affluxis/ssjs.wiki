**Usage**  
`mySharedObject.getPropertyNames()`

**Returns**  
An array containing all the property names of a shared object.

**Description**  
Method; enumerates all the properties for a given shared object.

**Example**  
This example calls `getPropertyNames` on the `sharedInfo` shared object and enumerates those property names in a `for` loop.

`myInfo = Af2SharedObject.get('foo');`  
`var addr = myInfo.getProperty('address');`  
`myInfo.setProperty('city', 'San Francisco');`  
`var names = sharedInfo.getPropertyNames();`  
`for (x in names) {`  
  `trace('Value of property ' + x + ' = ' + names[x]);`  
`}`
