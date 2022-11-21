**Usage**  
`fileObject.rename(name)`

**Parameters**  
`name` - The new name for the file or directory.

**Returns**  
A Boolean value indicating whether the file or directory was renamed or moved successfully (`true`) or not (`false`).

**Description**  
Method; moves or renames a file or directory.

**Example**  
The following code lets you execute code when `myFileObject` is renamed:

`if(myFileObject.rename('/logs/hello.log.old')) {`  
  `// Do something here.`  
`}`