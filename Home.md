Server-Side Communication JavaScript is a scripting language on the server that lets you develop efficient and flexible client-server applications. For example, you can use server-side JavaScript to control login procedures, control events in connected clients, determine what users see in their applications, and communicate with other servers. You can also use server-side scripting to allow users to update and share information. Server-side JavaScript is based on the ECMA-262 specification (ECMAScript 1.5) and lets you access the core JavaScript server object model. Server-side JavaScript provides global methods and objects and exposes a rich object model for developing communication applications. You can also create your own objects, properties, and methods. This dictionary provides detailed information about the objects and their properties, methods, and events.

**Using server-side JavaScript**

To use server-side JavaScript with a server application, you write the code, copy the script into the appropriate server directory, and run the client application that connects to the server. Create the server-side JavaScript file and name it main.asc. All JavaScript code that is embedded in the script file and not inside a function body executes once when the application is loaded but before the `application.onAppStart` event handler is called.

**To install and test the server-side ActionScript file, do the following:**
1. Locate the applications directory.
2. Create a subdirectory in the server-side application directory called _appName_, where _appName_ is a name you choose as the filename of your application. You must pass this name as a parameter to the `Af2NetConnection.connect` method in the client-side runtime.
3. Place the main.asc file in the _appName_ directory.
4. The client-side runtime must contain code that passes _appName_ to the `connect` method of the Af2NetConnection object, as shown in the following example:

`nc = new Af2NetConnection();`  
`nc.connect('subdomain.domain.com/vhost/myAppName');`

**Specifying instances**

By specifying a unique application instance name after an application name, you can run multiple instances of a single application. For example, subdomain.domain.com/vhost/support/session215 specifies a customer support application named "support" and refers to a specific session of that application named "session215". All users who connect to the same instance name can communicate with each other by referencing the same streams or shared objects. Only one level of application instance is supported.

**Using JavaScript syntax**

You must follow all syntax rules of JavaScript. For example, JavaScript is case-sensitive and does not allow punctuation other than underscores (_) and dollar signs ($) in names. You can use numbers in names, but names cannot begin with a number.
