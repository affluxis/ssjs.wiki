The **server.js** file is located at the root level of the conf directory and contains the following properties:

* `Af2AudioZmqAddress` specifies the address of ØMQ/Protobuf channel for Af2Audio object communication.
* `Af2ServerZmqAddress` specifies the address of ØMQ/Protobuf channel for server communication.
* `Af2StreamZmqAddress` specifies the address of ØMQ/Protobuf channel for Af2Stream object communication.
* `Af2VideoZmqAddress` specifies the address of ØMQ/Protobuf channel for Af2Video object communication.
* `FfmpegPath` specifies the path to the FFmpeg executabvle.
* `Username` specifies the username of server root administrator.
* `Password` specifies the password of server root administrator.
* `VHostUsername` specifies the username of server console administrator.
* `VHostPassword` specifies the password of server console administrator.

The **application.js** file contains the settings for application instances that will run on the server and contains the following properties:

`{`  
  `MaxAppIdleTime: 1200`  
`}`

The properties in the application.js file perform the following functions:

* `MaxAppIdleTime` indicates the number of seconds between the last client disconnection and the unloading of the application instance from the server’s memory. The default is 1200 seconds (20 minutes). If this value is set to 0 or less, the default is used.

