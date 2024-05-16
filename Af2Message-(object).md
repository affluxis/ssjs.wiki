The Af2Message object lets you handle server-side messaging with third-party services using binary communication format. You can create a server-side message object with JavaScript by calling Af2Message.get.

The data format is defined by the following Protobuf (v3.9.2) structure:

`//`  
`//  Af2MessageDto.proto`  
`//  Affluxis - support@affluxis.com`  
`//`  
`//  Created by Affluxis on Apr 09, 2024.`  
`//  Copyright © 2024 Affluxis. All rights reserved.`  
`//`  
  
`syntax = "proto3";`  
  
`message Af2Message {`  
  `bytes data = 1;`  
  `string application = 2;`  
  `string instance = 3;`  
  `string name = 4;`  
`}`  
