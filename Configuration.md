The server.js file is located at the root level of the conf directory and contains the following properties:



The application.js file contains the settings for application instances that will run on the server and contains the following properties:

`{`  
  `MaxAppIdleTime: 1200`  
`}`

The properties in the application.js file perform the following functions:

* `MaxAppIdleTime` indicates the number of seconds between the last client disconnection and the unloading of the application instance from the server’s memory. The default is 1200 seconds (20 minutes). If this value is set to 0 or less, the default is used.

