```
{
  entities: {
    users: {
      1: {
        id: 1,
        user_tag: "Gabriel#1234",
        email: "gabe@gmail.com",
        avatar: "gabe.png",
        status: 'away'
      }
    },

    servers: {
      1: {
        id: 1,
        name: "Village People Fans",
        owner_id: 1,
        is_public: true 
      },

      2: {
        id: 2,
        name: "A whole new world",
        owner_id: 1,
        public: false
      }
    },

    channels: {
      1: {
        id: 1,
        server_id: 1,
        name: "general"
      },

      2: {
        id: 2,
        server_id: 1,
        name: "music"
      },
    },

    friendships: {
      1 {
        id: 1,
        userId: 1,
        friendId: 2
      }
    },

    messages: {
      1: {
        id: 1,
        creator_id: 1,
        message_location_id: 1,
        replied_message_id: null,
        content: "has anyone actually gone down to the YMCA?"
      },
    },

    reactions: {
      1: {
        id: 1,
        server_id: null,
        image_url: "smile.jpg",
        name: smile,
      },
    },

    roles: {
      1: {
        id: 1,
        name: moderator,
        color: "white",
        server_id: 1,
      },
    },
  },

  session: {
    currentUserId: 1
  },

  errors: {
    login: ["Invalid email or password"]
  }
}
```