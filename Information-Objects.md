The Af2FFmpeg, Af2FFprobe, Af2File, Af2NetStream, Af2SharedObject, and Af2Stream objects provide an onStatus/onResult event handler that uses an information object for providing information, status, or error messages. To respond to this event handler, you must create a function to process the information object, and you must know the format and contents of the information object returned. An information object has the following properties: `level`, `code`, and `descript`. All information objects have level and code properties, but only some have the description properties, and/or other properties, such as `name`. The following tables list the `code` and `level` properties as well as the meaning of each information object.

**Af2Application information objects**  
`Af2FFmpeg.Command.Error`, error, FFmpeg execution failed.  
`Af2FFmpeg.Command.Complete`, status, FFmpeg command execution completed.  
`Af2FFmpeg.Command.Processing`, status, FFmpeg command execution process.  
`Af2FFmpeg.Command.Start`, status, FFmpeg command started execution.  

`Af2FFprobe.Command.Error`, error, FFprobe execution failed.  
`Af2FFprobe.Command.Complete`, status, FFprobe command execution completed.  
`Af2FFprobe.Command.Processing`, status, FFprobe command execution process.  
`Af2FFprobe.Command.Start`, status, FFprobe command started execution.  

`Af2File.Directory.Copy`, error, Directory copy failed.  
`Af2File.Directory.Create`, error, Directory create failed.  
`Af2File.Directory.Remove`, error, Directory deletion failed.  
`Af2File.Directory.Rename`, error, Directory rename failed.  
`Af2File.File.Copy`, error, File copy failed.  
`Af2File.File.Remove`, error, File deletion failed.  
`Af2File.File.Rename`, error, File rename failed.  
`Af2File.File.WriteByte`, error, File write byte failed.  
`Af2File.File.WriteText`, error, File write text failed.  

`Af2NetStream.Play.Failed`, error, Playback failed for a reason other than listed.  
`Af2NetStream.Play.Start`, status, Play was started.  
`Af2NetStream.Play.Stop`, status, Play was stopped.  
`Af2NetStream.Publish.Failed`, error, Publish failed for a reason other than listed.  
`Af2NetStream.Publish.Start`, status, Publishing has started.  
`Af2NetStream.Record.Start`, status, Recording has started.  
`Af2NetStream.Record.Stop`, status, Recording has stopped.  
`Af2NetStream.Unpublish.Success`, status, Publishing has stopped.  
`Af2Stream.Publish.Failed`, error, Publish failed for a reason other than listed.  
`Af2Stream.Publish.Start`, status, Publishing has started.  
`descript.audioCodec` - current audio codec of a playing/publishing stream.  
`descript.info` - extra status information if any.  
`descript.name` - playing/publishing stream name.  
`descript.recordExt` - recorded file extension (if any).  
`descript.recordName` - recorded file name (if any).  
`descript.videoCodec` - current video codec of a playing/publishing stream.  

**Af2SharedObject result objects**  
`method` - a RMI method name that was issued either by the client or the server.  
`parameters` - any optional parameters sent along with the invocation.
