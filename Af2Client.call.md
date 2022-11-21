**Usage**  
`Af2Client.call(methodName, [resultObj, [pN]])`

**Parameters**  
`methodName` - A method to invoke on the client runtime.  
`resultObj` - An optional parameter that is required when the sender expects a return value from the client. If parameters are passed but no return value is desired, pass the value `null`. The result object can be any object you define and, in order to be useful, should have two methods that are invoked when the result arrives: `onResult` and `onStatus`. The `resultObj.onResult` event is triggered if the invocation of the remote method is successful; otherwise, the `resultObj.onStatus` event is triggered.  
`pN` - An optional parameter that can be of any JavaScript type, including a reference to another JavaScript object. These parameters are passed to the `methodName` parameter when the method executes on the client runtime. If you use these optional parameters, you must pass in some value for `resultObject`; if you do not want a return value, pass `null`.

**Returns**  
Nothing.

**Description**  
Method; executes a method on the originating client runtime or on another server. The remote method may optionally return data, which is returned as a result to the `resultObj` parameter, if it is provided. The remote object is typically a webrtc client connected to the server, but it can also be a rtmp client. Remote methods for rtmp clients are not supported.

**Example**
The following example shows a client-side script that defines a function called `random`, which generates a random number:

`nc = new Af2NetConnection();`  
`nc.connect('subdomain.domain.com/vhost/someApp/someInst');`  
`nc.random = function() {`  
  `return (Math.random());`  
`};`

The following server-side script uses the `Af2Client.call` method inside the `Af2Aapplication.onConnect` handler to call the `random` method that was defined on the client side. The server-side script also defines a function called `randHander`, which is used in the `Af2Client.call` method as the `resultObj` parameter.

`Af2Application.onConnect = function(clientObj) {`  
  `trace('we are connected');`  
  `Af2Application.acceptConnection(clientObj);`  
  `clientObj.call('random', new randHandler());`  
`};`  
`randHandler = function() {`  
  `this.onResult = function(res) {`  
    `trace('random num: ' + res):`  
  `}`  
  `this.onStatus = function(info) {`  
    `trace('failed and got:' + info.code);`  
  `}`  
`};`
