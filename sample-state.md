# Sample State

```js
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
        img_url: "testimageurl"
      },
      12: {
        id: 12,
        username: "testuser",
        img_url: "testimageurl"
      },
      15: {
        id: 15,
        username: "testuser",
        img_url: "testimageurl"
      },
    },
    servers: {
      2: {
        id: 2,
        name: "testserver",
        description: "testdescription",
        img_url: "testimageurl"
      },
      3: {
        id: 3,
        name: "testserver",
        description: "testdescription",
        img_url: "testimageurl"
      },
      9: {
        id: 9,
        name: "testserver",
        description: "testdescription",
        img_url: "testimageurl"
      },
    },
    direct_messages: {
      10: {
        id: 10,
        user_id: 3,
        body: "body"
      },
      12: {
        id: 12,
        user_id: 8,
        body: "body"
      },
      15: {
        id: 15,
        user_id: 22,
        body: "body"
      },
    }
  },
  ui: {
    online: 3,
    status: online,
    loading: true/false
  },
  errors: {
    messsageForm: ["Message can't be blank"],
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