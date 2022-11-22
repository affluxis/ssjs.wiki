**Usage**  
`s.play(object)`

**Parameters**  
`object` - What/how to play.

**Returns**  
A Boolean value: `true` if the `Af2Stream.play` call is accepted by the server and added to the playlist; `false` otherwise. The `Af2Stream.play` method can fail if the server fails to find the stream or if an error occurs.

If the `object` parameter is `false`, the stream stops playing. A Boolean value of `true` is returned if the stop succeeds; `false` otherwise.

**Description**  
Method; controls the data source of a stream. The `Af2Stream.play` method allows you to do the following:

* start playing a source video on a canvas
* start playing source videos on a canvas
* control layout of videos added to a playlist

You can combine multiple streams to create a playlist for clients. The server-side `Af2Stream.play` method behaves a bit differently than the `Af2NetStream.play` method on the client side. A `play` call on the server is similar to a `publish` call on the client. It controls the source of the data that is coming into a stream. When you call `Af2Stream.play` on the server, the server becomes the publisher. If the `object` parameter is a string, the server playlist plays the source full screen on a canvas. If the `object` parameter is an array, the following layout rules apply:

* you may play as many sources on a canvas as needed
* a canvas is the main playback area where sources are appended/removed
* layout can be applied to all sources according to the following format

**Example**  
The following example uses the `Af2Application.acceptConnection` method to accept the connection from client1:

`Af2Application.onConnect = function(client1) {`  
  `// insert code here`  
  `Af2Application.acceptConnection(client1);`  
  `client1.call('welcome');`  
`};`
