**Usage**  
`Af2Client.protocol`

**Description**  
Property (read-only); contains the connection protocol of the client. Valid values are `webrtc` and `rtmp`.

**Example**  
The following example uses the `Af2Client.protocol` property to check the potential client type. 

`Af2Application.onConnect = function(newClient, parameters) {`  
  `trace('Client protocol is ' + newClient.protocol)`;    
`}`
