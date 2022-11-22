**Usage**  
`myNetConnection.call(method, [resultObj, pN])`

**Parameters**  
`method` - Request type, can be either GET or POST.  
`resultObj` - An optional parameter that is used to handle return values from the server. The result object can be any object you defined and can have two defined methods to handle the returned result: `onResult` and `onStatus`. If an error is returned as the result, `onStatus` is invoked; otherwise, `onResult` is invoked.  
`pN` - An optional parameter of JavaScript object type. This parameter is passed to the remote application server as a JSON string.

**Returns**  
Nothing.

**Description**  
Method; invokes a command or method on an application server to which the application instance is connected.

**Example**  
The following example uses a request to make a call to an application server. This allows the server to connect to an application server and invoke a method.

`nc = new Af2NetConnection();`  
`nc.connect('http://www.domain.com/java');`  
`nc.call('POST', newResult(), { myProp: 'abc' });`
