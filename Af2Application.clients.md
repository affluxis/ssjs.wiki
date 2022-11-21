**Usage**  
`Af2Application.clients`

**Description**  
Property (read-only); an object containing all the rtmp/webrtc clients currently connected to the application instance. The object is a regular JavaScript object. Each element in the object is a reference to a Af2Client object instance, and you can use the `Object.keys(Af2Application.clients).length` property to determine the number of users connected to the application instance. You can use the array access operator (`[]`) with the `Af2Application.clients` property to access elements in the object by id. The object used for the `clients` property is an object and it acts the same. You can use the following syntax to iterate through the object:

`for(var i in Af2Application.clients) {`  
  `// insert code here`  
`}`

**Example**  
This example uses a `for` loop to iterate through each member of the `Af2Application.clients` object and calls the method `serverUpdate` on each client:

`for (var i in Af2application.clients) {`  
  `Af2Application.clients[i].call('serverUpdate');`  
`}`
