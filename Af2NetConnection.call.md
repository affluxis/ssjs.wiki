**Usage**  
`myNetConnection.call(method, [pN])`

**Parameters**  
`method` - Request type, can be either GET or POST.  
`pN` - An optional parameter of JavaScript object type. This parameter is passed to the remote application server as a JSON string.

**Description**  
Method; invokes a command or method on an application server to which the application instance is connected.

**Example**  
The following example uses a request to make a call to an application server. This allows the server to connect to an application server and invoke a method.

`nc = new Af2NetConnection();`  
`nc.connect('http://www.domain.com/java');`  
`nc.call('POST', { myProp: 'abc' });`
