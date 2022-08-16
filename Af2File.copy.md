**Usage**  
`fileObject.copy(name)`

**Parameters**  
`name` - Specifies the name of the destination file or directory. The name can contain only UTF-8 characters; high byte values can be encoded using the URI character-encoding scheme.

**Returns**  
A Boolean value indicating whether the file or directory was copied successfully (`true`) or not (`false`).

**Description**  
Method; copies a file or directory to a different location or copies it to the same location with a different name. The method returns `false` if the source file or directory or target directory doesn't exist.

**Example**  
The following code copies the file set by `myFileObj `file object to the location provided by the parameter:

`if (myFileObj.copy('/logs/backup/hello.log)) {`  
  `// Do something here.`  
`}`

The following code copies the directory set by `myFileObj `file object to the location provided by the parameter:

`if (myFileObj.copy('/logs/backup/)) {`  
  `// Do something here.`  
`}`