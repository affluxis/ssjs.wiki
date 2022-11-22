**Usage**  
`mySharedObject.size()`

**Returns**  
An integer indicating the number of properties.

**Description**  
Method; returns the total number of valid properties in a shared object.

**Example**  
This example gets the number of properties of a shared object and assigns that number to the variable `len`:

`var myShared = Af2SharedObject.get('foo', true);`  
`var len = myShared.size();`
