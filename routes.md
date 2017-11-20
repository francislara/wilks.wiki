# Wilks Routes

## Frontend Routes

+ `/login`
+ `/register`
+ `/channels/:serverId` - server homepage
+ `/channels/:serverId/:channelId` - server channel
+ `/channels/:userId` - current user's friends
+ `/channels/:userId/:directMessageId` - direct message with friends
---
## API Endpoints

### `users`

### `channels`

+ `GET api/channels/:channelId` - Returns a channel
+ `PATCH api/channels/:channelId` - Edit a channel
+ `DELETE api/channels/:channelId` - Delete a channel
+ `GET api/channels/:channelId/messages` - Returns the messages for a channel
+ `GET api/channels/:channelId/messages/:messageId` - Returns a specific message in a channel
+ `POST api/channels/:channelId/messages` - Posts a message to a channel 
+ `PATCH api/channels/:channelId/messages/:messageId` - Edits a specific message
+ `DELETE api/channels/:channelId/messages/:messageId` - Deletes a specific message

