**Usage**  
`Af2SharedObject.clear()`

**Description**  
Method; deletes all properties and sends a 'clear' event to all clients that subscribe to a persistent shared object. The persistent data object is also removed from persistent shared object. You can use `Af2SharedObject.clear` when you do not want to use a shared object anymore and want to remove it from the server completely. This method lets you create shared objects that persist only for a specified time.

**Example**  
The following example calls the `clear` method on the shared object `myShared`:

`var myShared = Af2SharedObject.get('foo', true);`  
`myShared.clear();`
