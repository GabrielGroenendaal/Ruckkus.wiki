```
{
  entities: {
    users: {
       byId: {
            1: { 
               id: 1,
               user_tag: "Clefairy#1234",
               email: "Clefairy@gmail.com",
               avatar: "Clefairy.png",
               status: 'away'
            },
            2: { 
               id: 2,
               user_tag: "Geodude#1234",
               email: "Geodude@gmail.com",
               avatar: "Geodude.png",
               status: 'online'
            },
           3: { 
               id: 3,
               user_tag: "Ledian#1234",
               email: "Ledian@gmail.com",
               avatar: "Ledian.png",
               status: 'online'
            },
       },
       allIds: [1,2,3]
    },

    servers: {
       byId: {
            1: { 
               id: 1,
               name: "Rock Types Rule",
               owner_id: 2,
               is_public: true
            },
            2: { 
               id: 2,
               name: "The Hive",
               owner_id: 3,
               is_public: false
            }
       },
       allIds: [1,2]
    },
    
    channels: {
       byId: {
            1: { 
               id: 1,
               name: "Gravity, our enemy",
               server_id: 1
            },
            2: { 
               id: 2,
               name: "Pollination and You",
               server_id: 2,
            },
            3: { 
               id: 3,
               name: "Stealth Rocks Discussion",
               server_id: 2,
            }
       },
       allIds: [1,2,3]
    },

    conversations: {
       byId: {
            1: { 
               id: 1,
               title: "Ledian, Geodude",
               creator_id: 1
            },
            2: { 
               id: 2,
               title: "Pokestar Studio GroupChat",
               creator_id: 2
            },
            3: { 
               id: 3,
               title: "Clefairy, Geodude, Ledian",
               creator_id: 3
            },
  
       },
       allIds: [1,2,3]
    },

    messages: {
       byId: {
            1: { 
               id: 1,
               creator_id: 1,
               message_location_id: 1,
               replied_message_id: null,
               content: "Did you know some rocks fall from the sky? Right out of space"
            },
            2: { 
               id: 2,
               creator_id: 2,
               message_location_id: 1,
               replied_message_id: 1,
               content: "Yeah those are called meteors idiot"
            },
            3: { 
               id: 3,
               creator_id: 1,
               message_location_id: 1,
               replied_message_id: 2,
               content: "That is extremely mean"
            },
            4: { 
               id: 4,
               creator_id: 3,
               message_location_id: 2,
               replied_message_id: null,
               content: "I've got some amazing types for people to pollinate flowers!"
            },
            5: { 
               id: 5,
               creator_id: 2,
               message_location_id: 3,
               replied_message_id: null,
               content: "Stealth Rocks are extremely useful"
            }     
       },
       allIds: [1,2,3,4,5]
    },

   reactions: {
       byId: {
            1: { 
               id: 1,
               server_id: 1,
               image_url: "./smile.png",
               name: "smile"
            },
            2: { 
               id: 2,
               server_id: 1,
               image_url: "./frown.png",
               name: "frown"
            }
       },
       allIds: [1, 2]
    },

   roles: {
       byId: {
            1: { 
               id: 1,
               server_id: 1,
               name: "moderator",
               color: "white"
            }
       },
       allIds: [1]
    },

    // Join Tables
    server_memberships: { byId: {}, allIds: [] }, 
    blocked_users: { byId: {}, allIds: [] }, 
    pinned_messages: { byId: {}, allIds: [] }, 
    reactions_on_messages: { byId: {}, allIds: [] }, 
    conversation_participants: { byId: {}, allIds: [] },
    friendships : { byId: {}, allIds: [] },
    roles_on_servers : { byId: {}, allIds: [] }
  },

  session: {
    currentUserId: 1
  },

  errors: {
    login: ["Invalid email or password"]
  }
}
```