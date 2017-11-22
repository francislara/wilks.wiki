# wilks Routes

## Frontend Routes

+ `/login`
+ `/register`
+ `/servers/:serverId` - server homepage
+ `/servers/:serverId/:channelId` - server channel
+ `/servers/@me` - current user's friends
+ `/servers/@me/:directMessageId` - directly message other users
---
## API Endpoints

### `users`

+ `GET api/users/@me` - Returns the current user
+ `GET api/users/:userId` - Returns a user
+ `POST api/users` - Creates a new user
+ `PATCH api/users/@me` - Edits the current user
+ `GET api/users/@me/servers` - Returns the current user's servers
+ `DELETE api/users/@me/severs/:serverId` - Removes a server from the current user's server list
+ `GET api/users/@me/channels` - Returns a user's DMs
+ `POST api/users/@me/channels` - Create's a new DM channel for the current user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `channels`

+ `GET api/channels/:channelId` - Returns a channel
+ `PATCH api/channels/:channelId` - Edit a channel
+ `DELETE api/channels/:channelId` - Delete a channel
+ `GET api/channels/:channelId/messages` - Returns the messages for a channel
+ `GET api/channels/:channelId/messages/:messageId` - Returns a specific message in a channel
+ `POST api/channels/:channelId/messages` - Posts a message to a channel 
+ `PATCH api/channels/:channelId/messages/:messageId` - Edits a specific message
+ `DELETE api/channels/:channelId/messages/:messageId` - Deletes a specific message

### `servers`

+ `POST api/servers` - Creates a new server
+ `GET api/servers/:serverId` - Returns a server
+ `PATCH api/servers/:serverId` - Edits a server
+ `DELETE api/servers/:serverId` - Deletes a server
+ `GET /api/servers/:serverId/channels` - Returns a server's list of channels
+ `POST /api/servers/:serverId/channels` - Creates a new channel for the server
+ `PATCH /api/servers/:serverId/channels` - Edit the channel list (order/name)
+ `GET /api/server/:serverId/members/:userId` - Returns a member of the server
+ `GET /api/server/:serverId/members/` - Returns a server's list of members


