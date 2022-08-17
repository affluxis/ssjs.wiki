**Usage**  
`fileObject.remove(recursive)`

**Parameters**  
`recursive` - `true` to remove directories, subdirectories, and files in path; otherwise, `false`.

**Returns**  
A Boolean value indicating whether the file or directory was removed successfully (`true`) or not (`false`).

**Description**  
Method; removes the file or files, directory, and subdirectories specified by the Af2File object.

**Example**  
The following if statement lets you execute code when myFileObject is removed:

`if(myFileObject.remove()) {`  
  `// Do something here.`  
`}`