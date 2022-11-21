**Usage**  
`fileObject.isDirectory`

**Description**  
Property (read-only); a Boolean value indicating whether the file is a directory (`true`) or not (`false`). An Af2File object that represents a directory has properties that represent the files and directories contained in the directory and subdirectories. These properties have the same names as the files and directories in the directory and subdirectories, as shown in the following example:

`myDir = new Af2File("/some/directory");`  
`myFileInDir = myDir.foo;`

The following example uses named property lookup to refer to files that do not have valid property names:

`mySameFileInDir = myDir["foo"];`  
`myOtherFile = myDir["some long filename with spaces and such"];`