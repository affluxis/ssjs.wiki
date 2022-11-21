**Usage**  
`Af2Application.onStatus = function(infoObject) {`  
  `// insert code here`  
`};`

**Parameters**  
`infoObject` - An object that contains the error level, code, and a description.

**Returns**  
Nothing.

**Description**  
Event handler; invoked when the server encounters an error while processing a message that was targeted at this application instance. The `Af2Application.onStatus` event handler is the root for any server-side object messages that don’t find handlers. Also, there are a few status calls that come only to `Af2Application.onStatus`. This event handler can be used for debugging messages that generate errors.

**Example**  
The following example defines a function that sends a trace statement whenever the `Af2Application.onStatus` method is invoked. You can also define a function that gives users specific feedback about the type of error that occurred.

`Af2Application.onStatus = function(infoObject) {`  
  `trace('An application error occurred');`  
`};`
