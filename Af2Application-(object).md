The Af2Application object contains information about an application instance that lasts until the application instance is unloaded. An application is a collection of stream objects, shared objects, and clients (connected users). Each application has a unique name, and you can create multiple instances of an application. The Af2Application object lets you accept and reject client connection attempts, register and unregister classes and proxies, and create functions that are invoked when an application starts or stops or when a client connects or disconnects. Besides the built-in properties of the Af2Application object, you can create other properties of any legal JavaScript type, including references to other JavaScript objects. For example, the
following lines of code create a new property of type `array`and a new property of type `number`:

`Af2Application.myarray = new Array();`  
`Af2Application.num_requests = 1;`
