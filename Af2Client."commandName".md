**Usage**  
`function onMyClientCommand([pN]) {`  
  `// insert code here`  
  `return val;`  
`}`

**Parameters**  
`pN` - Optional parameters passed to the command message handler if the message contains parameters you defined. These parameters are the  objects passed to the `Af2NetConnection.call` method.

**Returns**  
Any JavaScript object you define. This object is serialized and sent to the client as a response to the command only if the command message supplied a response handler.

**Description**  
Event handler; invoked when a client calls the `Af2NetConnection.call` method. A command name parameter is passed to `Af2NetConnection.call` on the client side, which causes the server to search the Af2Client object instance on the server side for a function that matches the command name parameter. If the parameter is found, the method is invoked and the return value is sent back to the client.

**Example**  
This example creates a method called `sum` as a property of the Af2Client object `newClient` on the server side:

`newClient.sum = function sum(info) {`  
  `trace(info.myProp);`  
  `return { yourProp: 'yourVal' };`  
`};`

The `sum` method can then be called from `Af2NetConnection.call` on the client side, as shown in the following example:

`nc = new NetConnection();`  
`nc.onResult = function(info) {`  
  `output += 'sum is ' + info.yourProp;`  
`};`  
`nc.connect('subdomain.domain.com/vhost/myApp');`  
`nc.call('sum', true, { myProp: 'myVal' });`  

The `sum` method can also be called on the server side, as shown here:

`newClient.sum();`

The following example creates two functions that you can call from either a client-side or server-side script:

`Af2Application.onConnect = function(clientObj) {`  
  `// Add a callable function called 'foo'; foo returns the number 8`  
  `clientObj.foo = function() {`  
    `return { num: 8 };`  
  `};`  
  `// Add a remote function that is not defined in the onConnect call`  
  `clientObj.bar = Af2Application.barFunction;`  
`};`  
`// The bar function adds the two values it is given`  
`Af2Application.barFunction = function(info) {`  
  `return { res: info.val0 + info.val1 };`  
`};`
