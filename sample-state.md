# Sample State

```js
| column name     | data type      | details                   |
| :-------------- | :------------- | :------------------------ |
| id              | integer        | not null, primary key     |
| username        | string         | not null                  |
| email           | string         | not null, indexed, unique |
| password_digest | string         | not null                  |
| session_token   | string         | not null, indexed, unique |
| img_url         | string         |                           |
| created_at      | datetime       | not null                  |
| updated_at      | datetime       | not null                  |
----------------------------------------------------------------


| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| id              | integer        | not null, primary key          |
| name            | string         | not null, indexed, unique      |
| description     | textarea       | not null                       |
| user_id         | integer        | not null, indexed, foreign key |
| img_url         | string         |                                |
| created_at      | datetime       | not null                       |
----------------------------------------------------------------



| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| id              | integer        | not null, primary key          |
| name            | string         | not null, indexed, unique      |
| description     | textarea       | not null                       |
| server_id       | integer        | indexed, foreign key           |
| user_id         | integer        | indexed, foreign key           |
| created_at      | datetime       | not null                       |
----------------------------------------------------------------


| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| id              | integer        | not null, primary key          |
| body            | textarea       | not null                       |
| channel_id      | integer        | not null, indexed, foreign key |
| user_id         | integer        | not null, indexed, foreign key |
| created_at      | datetime       | not null                       |
----------------------------------------------------------------



{
  entities: {
    user: {
      id: 1,
      username: "testuser_123",
      friends: [4, 12, 15],
      servers: [2, 3, 9],
      direct_messages: [10, 12, 15],
    },
    friends: {
      4: {
        id: 4,
        username: "testuser",
        img_url: "testimageurl",
        mutual_servers: [2, 3]
      },
      12: {
        id: 12,
        username: "testuser",
        img_url: "testimageurl",
        mutual_servers: [2]
      },
      15: {
        id: 15,
        username: "testuser",
        img_url: "testimageurl",
        mutual_servers: [2, 3, 9]
      },
    },
    servers: {
      2: {
        id: 2,
        name: "testserver",
        description: "testdescription",
        img_url: "testimageurl",
        channels: [1]
      },
      3: {
        id: 3,
        name: "testserver",
        description: "testdescription",
        img_url: "testimageurl",
        channels: [2]
      },
      9: {
        id: 9,
        name: "testserver",
        description: "testdescription",
        img_url: "testimageurl",
        channels: [2, 3]
      },
    },
    channels: {
      1: {
        id: 1,
        name: "channel1",
        server_id: 2,
        messages: [1, 2, 3]
      },
      2: {
        id: 2,
        name: "channel2",
        server_id: 3,
        messages: [4, 5]
      },
      3: {
        id: 3,
        name: "channel3",
        server_id: 9,
        messages: [8]
      }
    },
    messages: {
      1: {
        id: 1,
        body: "body",
        channel_id: 1,
        author_id: 1
      },
      2: {
        id: 2,
        body: "body",
        channel_id: 1,
        author_id: 2
      },
      3: {
        id: 3,
        body: "body",
        channel_id: 1,
        author_id: 1
      },
      4: {
        id: 4,
        body: "body",
        channel_id: 1,
        author_id: 1
      }, 
      5: {
        id: 5,
        body: "body",
        channel_id: 2,
        author_id: 1
      },
      8: {
        id: 8,
        body: "body",
        channel_id: 3,
        author_id: 1
      }
    }
    direct_messages: {
      10: {
        id: 10,
        author_id: 1,
        recipient_id: 4,
        body: "body"
      },
      12: {
        id: 12,
        author_id: 1,
        recipient_id: 3,
        body: "body"
      },
      15: {
        id: 15,
        author_id: 1,
        recipient_id: 8,
        body: "body"
      },
    }
  },
  ui: {
    online: 3,
    status: online,
    loading: true/false,
    modal: true/false
  },
  errors: {
    messsageForm: ["Message can't be blank"],
    session: ["You don't have the required permissions to do that"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "testuser",
      email: "testemail@email.com",
      img_url: "testimageurl"
    }
  }
}



```