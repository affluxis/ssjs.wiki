The Af2Audio object lets you handle server-side raw audio data from an incoming audio/video stream in an application instance. The audio data is always in a 16 bit PCM (Pulse Code Modulation) format with varying sampling rate and channels number. You can create a server-side audio object with JavaScript by calling Af2Audio.get. A user can access multiple audio/video streams at the same time, and there can be many Af2Audio objects active at the same time. You can use the raw array parts to further process, save, and/or change audio data.

The data format is defined by the following Protobuf structure:

