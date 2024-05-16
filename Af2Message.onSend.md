**Usage**  
`myMessage.onSend = function(infoObject) {`  
  `// Your code here`  
`}`

**Parameters**  
`infoObject` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a remote receiver sends a message.

**Example**  
The following example writes data about the result of a `Af2Message.send` command.

`myMessage.onSend = function(info) {`  
  `log += info + '\n';`  
`}`

**See also**  
[Af2Message.send](https://github.com/affluxis/ssjs/wiki/Af2Message.send)
