**Usage**  
`Af2Application.onAppStop = function() {`  
  `// insert code here`  
`};`

**Description**  
Event handler; invoked when the application is about to be unloaded by the server. You can define a function that executes when the event handler is invoked.

**Example**  
This example defines a function to perform the shutdown operations on the application. The function is then assigned to the event handler so that it executes when the handler is invoked.

`function onMyApplicationEnd(info) {`  
  `// Do all the application-specific shutdown logic...`  
  `// insert code here`  
`}`  
`Af2Application.onAppStop = onMyApplicationEnd;`
