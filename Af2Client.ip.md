**Usage**  
`Af2Client.ip`

**Description**  
Property (read-only); contains the IP address of the client.

**Example**  
The following example uses the `Af2Client.ip` property to verify whether a new client has a specific IP address. The result determines which block of code runs.

`Af2Application.onConnect = function(newClient, parameters) {`  
  `if(newClient.ip === '127.0.0.1') {`  
    `// insert code here`  
  `} else {`  
    `// insert code here`  
  `}`  
`}`
