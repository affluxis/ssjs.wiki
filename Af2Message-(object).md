The Af2Message object lets you handle server-side messaging with third-party services using binary communication format. The messaging data is in string/text format. You can create a server-side message object with JavaScript by calling Af2Message.get.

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
