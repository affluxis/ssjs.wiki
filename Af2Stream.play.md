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
* layout can be applied to all sources adhering to the following format

`[`  
  `0: {`  
    `isAspectRatio: false,`  
    `align: 'bottom/bottomCenter/center/left/right/top/topCenter',`  
    `height: { canvasOperation: 'divideHeight/divideWidth/equalHeight/equalWidth/multiplyHeight/multiplyWidth/subtractHeight/subtractWidth', canvasValue: 0, operation: 'add/subtract', value: 0 },`  
    `name: 'source',`  
    `paddingBottom: { canvasOperation: 'divideHeight/divideWidth/equalHeight/equalWidth/multiplyHeight/multiplyWidth/subtractHeight/subtractWidth', canvasValue: 0, operation: 'add/subtract', value: 0 },`  
    `paddingLeft: { canvasOperation: 'divideHeight/divideWidth/equalHeight/equalWidth/multiplyHeight/multiplyWidth/subtractHeight/subtractWidth', canvasValue: 0, operation: 'add/subtract', value: 0 },`  
    `paddingRight: { canvasOperation: 'divideHeight/divideWidth/equalHeight/equalWidth/multiplyHeight/multiplyWidth/subtractHeight/subtractWidth', canvasValue: 0, operation: 'add/subtract', value: 0 },`  
    `paddingTop: { canvasOperation: 'divideHeight/divideWidth/equalHeight/equalWidth/multiplyHeight/multiplyWidth/subtractHeight/subtractWidth', canvasValue: 0, operation: 'add/subtract', value: 0 },`  
    `width: { canvasOperation: 'divideHeight/divideWidth/equalHeight/equalWidth/multiplyHeight/multiplyWidth/subtractHeight/subtractWidth', canvasValue: 0, operation: 'add/subtract', value: 0 }`  
  `}`  
`];`

`index` - Number; the ordering of a source. The lower the value the lower the source moves on a canvas. The highest index brings the source to the top of all others in case it is superimposed  
`isAspectRatio` - Boolean; use this switch to control wether a source is to fill in the allocated area or show in full  
`align` - String; set source alignment relative to canvas  
`height` - Object; the height of the source  
`canvasOperation` - String; math operation relative to canvas  
`canvasValue` - Number; a value to apply to `canvasOperation`  
`operation` -  String; a static operation to apply to source dimensions non-relative to canvas  
`value` -  Number; a value to apply to `operation`   
`name` - String; the name of the source to append to a playlist within the application instance  

When doing layout math, mind not to trespass canvas height/width. If `canvasOperation` or `operation` is not specified it won't be applied.

**Example**  
The following commands add source(s) to the playlist.

The source is displayed full screen. These commands are equal:

`s.play('myStream');`  
`s.play([{ name: 'myStream', height: { canvasOperation: 'equalHeight' }, width: { canvasOperation: 'equalWidth' } }]);`  
`s.play([{ name: 'myStream', index: 0, height: { canvasOperation: 'equalHeight' }, width: { canvasOperation: 'equalWidth' } }]);`  
`s.play([{ name: 'myStream', align: 'center', index: 0, height: { canvasOperation: 'equalHeight' }, width: { canvasOperation: 'equalWidth' } }]);`

The source is displayed with height and width divided by 2 relative to the canvas (centred by default):

`s.play([{ name: 'myStream', height: { canvasOperation: 'divideHeight', canvasValue: 2 }, width: { canvasOperation: 'divideWidth', canvasValue: 2 } }]);`

The source is displayed divided by 2 height and width relative to the canvas aligned top right:

`s.play([{ name: 'myStream', align: 'right', height: { canvasOperation: 'divideHeight', canvasValue: 2 }, width: { canvasOperation: 'divideWidth', canvasValue: 2 } }]);`

The source is displayed width divided by 2 and height divided by 3 relative to the canvas aligned bottom right:

`s.play([{ name: 'myStream', align: 'right', height: { canvasOperation: 'multiplyHeight', canvasValue: 0.3 }, paddingLeft: { canvasOperation: 'multiplyWidth', canvasValue: 0.685 }, paddingTop: { canvasOperation: 'multiplyHeight', canvasValue: 0.675 }, width: { canvasOperation: 'divideWidth', canvasValue: 2 } }]);`

The source is displayed width divided by 2 with 300 units subtracted and height divided by 3 relative to the canvas aligned bottom centre:

`s.play([{ name: 'myStream', align: 'bottomCenter', height: { canvasOperation: 'multiplyHeight', canvasValue: 0.3 }, width: { canvasOperation: 'divideWidth', canvasValue: 2, operation: 'subtract', value: 300 } }]);`

Two sources are displayed width divided by 2 aligned vertically side by side:

`s.play([{ name: 'myStream', index: 0, align: 'left', height: { canvasOperation: 'equalHeight' }, width: { canvasOperation: 'divideWidth', canvasValue: 2 } }, { name: 'bg', index: 1, align: 'right', height: { canvasOperation: 'equalHeight' }, width: { canvasOperation: 'divideWidth', canvasValue: 2 } }]);`

Two sources are displayed in a PiP (Picture in Picture) mode with the bottom source (index 0) full screen and top source (index 1) superimposed, height and width divided by 3, aligned right with padding from top with 100 units:

`s.play([{ name: 'myStream', index: 0, height: { canvasOperation: 'equalHeight' }, width: { canvasOperation: 'equalWidth' } }, { name: 'bg', index: 1, align: 'right', height: { canvasOperation: 'multiplyHeight', canvasValue: 0.3 }, paddingTop: { operation: 'add', value: 100 },  width: { canvasOperation: 'divideWidth', canvasValue: 3 } }]);`

**See also**  
[Af2Stream.close](https://github.com/affluxis/af2_sscjs/wiki/Af2Stream.close)

