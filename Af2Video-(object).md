The Af2Video object lets you handle server-side raw video data from an incoming audio/video stream in an application instance. The video data is always in YUV420 format with variable height and width. You can create a server-side video object with JavaScript by calling Af2Video.get. A user can access multiple audio/video streams at the same time, and there can be many Af2Video objects active at the same time. You can use the raw array to further process, save, and/or change video data.

The data format is defined by the following Protobuf (v3.9.2) structure:

`//`  
`//  Af2AudioDto.proto`  
`//  Affluxis - support@affluxis.com`  
`//`  
`//  Created by Affluxis on Apr 22, 2024.`  
`//  Copyright © 2024 Affluxis. All rights reserved.`  
`//`  
  
`syntax = "proto3";`  
  
`message Af2SegmentRequest {`  
  `bytes data = 1;`  
  `string application = 2;`  
  `string instance = 3;`  
  `string stream = 4;`  
  `uint32 channels = 5;`  
  `uint32 sampling = 6;`  
`}`  
`message Af2SegmentResponse {`  
  `bool isData = 1;`  
  `bytes data = 2;`  
`}`
