The Af2Client object lets you handle each user, or client, connection to server application instance. The server automatically creates a Af2Client object when a user connects to an application instance; the object is destroyed when the user disconnects from the application instance. Users have unique Af2Client objects for each application instance to which they are connected. Thousands of Af2Client objects can be active at the same time. You can use the properties of the Af2Client object to determine the version, platform, and IP address of each client. Use the methods of the Af2Client object to call methods in client-side runtimes. When you call `Af2NetConnection.call` from a client-side  runtime, the method that executes in the server-side script must be a method of the Af2Client object. In your server-side script, you must define any method that you want to call from the client-side runtime. You can also call any methods you define in the server-side script directly from the Af2Client object instance in the server-side script. If all instances of the Af2Client object (each client in an application instance) require the same methods or properties, you can add those methods and properties to the class itself instead of adding them to each instance of a class. This process is called extending a class. You can extend any server-side or client-side class. To extend a class, instead of defining methods inside the constructor function of the class or assigning them to individual instances of the class, you assign methods to the `prototype` property of the constructor function of the class. When you assign methods and properties to the `prototype` property, the methods are automatically available to all instances of the class. Extending a class lets you define the methods of a class separately, which makes them easier to read in a script. And more importantly, it is more efficient to add methods to `prototype`, otherwise the methods are re-interpreted each time an instance is created. The following code shows how to assign methods and properties to an instance of a class. During `Af2Application.onConnect`, a client instance `clientObj` is passed to the server-side script as a parameter. You can then assign a property and method to the client instance:

`Af2Application.onConnect = function(clientObj) {`  
  `clientObj.birthday = myBDay;`  
  `clientObj.calculateDaysUntilBirthday = function() {`  
    `// insert code here`  
  `};`  
`};`

The above example works, but must be executed every time a client connects. If you want the same methods and properties to be available to all clients in the `Af2Application.clients` array without defining them every time, you must assign them to the `prototype` property of the Af2Client object There are two steps to extending a built-in class using the `prototype` method. You can write the steps in any order in your script. The following example extends the built-in Af2Client object, so the first step is to write the function that you will assign to the `prototype` property:

`// first step: write the function`  
`function Af2Client_createFriendlyUniqueID(event) {`  
  `var ipStr = this.ip;`  
  `// "ip" property is already built-in to the client class`  
  `var uniqueID = "re123mn"`  
  `// you would need to write code in the above line`  
  `// that creates a unique ID for each client instance`  
  `return uniqueID + '_' + event;`  
`}`

`// second step: assign prototype methods to the functions`  
`Af2Client.prototype.createUniqueID = Af2Client_createFriendlyUniqueID;`  
`// a good naming convention is to start all class method`  
`// names with the name of the class, followed by an underscore`  

You can also add properties to `prototype`, as shown in the following example:

`Af2Client.prototype.company = "Affluxis";`

The methods are available to an application instance, so within `Af2Application.onConnect`, which is passed a `clientObj` argument, you can write the following code:

`Af2Application.onConnect = function(clientObj) {`  
  `var clientID = clientObj.createUniqueID(clientObj.id);`  
`};`