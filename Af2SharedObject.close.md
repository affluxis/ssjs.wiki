**Usage**  
`mySO.close()`

**Description**  
Method; detaches a reference from a shared object. A call to the `Af2SharedObject.get` method returns a reference to a shared object instance. The reference is valid until the variable that holds the reference is no longer in use and the script is garbage-collected. To destroy a reference immediately, you can call `Af2SharedObject.close`.

**Example**  
In this example, `mySO` is attached as a reference to shared object `foo`. When you call `mySO.close` you detach the reference `mySO` from the shared object `foo`.

`mySO = Af2SharedObject.get('foo');`  
`// insert code here`  
`mySO.close();`  

**See also**  
[Af2SharedObject.get](https://github.com/affluxis/af2_sscjs/wiki/Af2SharedObject.get), [Af2SharedObject.flush](https://github.com/affluxis/af2_sscjs/wiki/Af2SharedObject.flush)
