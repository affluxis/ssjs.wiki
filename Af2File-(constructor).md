**Usage**  
`fileObject = new Af2File(name)`

**Parameters**  
`name` - Specifies the name of the file or directory. The name can contain only UTF-8 encoded characters; high byte values can be encoded using the URI character encoding scheme.

**Returns**  
A Af2File object if successful; otherwise, `undefined`.

**Description**  
Constructor; to create an instance of the Af2File class, use the standard syntax for object creation.

**Example**  
The following code creates an instance of the Af2File class:

`var errorLog = new Af2File('/logs/error.txt');`