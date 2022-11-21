**Usage**  
`Af2Application.vhostPath`

**Description**  
Property (read-only); contains the name of the server virtual host physical directory.

**Example**  
The following example checks the `vhostPath` property against a specific string before it executes some code:

`if(Af2Application.vhostPath === '/opt/affluxis/') {`  
  `// insert code here`  
`}`
