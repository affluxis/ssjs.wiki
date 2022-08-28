**Usage**  
`Af2Client.agent`

**Description**  
Property (read-only); contains the version and platform information of the client runtime.

**Example**  
The following example checks the `agent` property against the string '`WIN`' and executes different code depending on whether they match. This code is written inside an `onConnect` function.

`function onConnect(newClient, name) {`  
  `if(newClient.agent.indexOf('WIN') > -1) {`  
    `trace("Windows user");`  
  `} else {`  
    `trace("non Windows user.agent is" + newClient.agent);`  
  `}`  
`}`
