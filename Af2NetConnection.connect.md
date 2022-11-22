**Usage**  
`myNetConnection.connect(URI)`

**Parameters**  
`URI` - A URI to connect to.

**Description**  
Method; connects to the host. The host URI has the following format: _[protocol://]host[:port]/appName]_. For example, the following is a legal URI: `http://appServer.mydomain.com/webApp`.

**Example**  
The following example creates a connection to an application server for the `myConn` instance of Af2NetConnection:

`myConn = new Af2NetConnection();`  
`myConn.connect('http://www.xyz.com/myApp');`
