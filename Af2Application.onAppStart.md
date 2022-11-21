**Usage**  
`Af2Application.onAppStart = function() {`  
  `// insert code here`  
`};`

**Returns**  
Nothing.

**Description**  
Event handler; invoked when the server first loads the application instance. You use this handler to initialize an application state.

**Example**  
The following example defines an anonymous function for the `Af2Application.onAppStart` event handler that sends a `trace` message:

`Af2Application.onAppStart = function() {`  
  `trace ('onAppStart called');`  
`};`
