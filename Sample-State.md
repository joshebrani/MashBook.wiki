```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "numba1@abc.com",
        fname: "numero",
        lname: "uno",
        birthday: 01/01/1997,
        bio: "Cool dude!",
        city: "New York",
        work: "Unemployed",
        school: "AA",
        gender: "female",
        profilePicUrl: "assets/profilepics/numero1.jpg",
        coverPicUrl: "assets/coverpics/numba1.jpg"
      },
      2: {
        id: 2,
        email: "joshe@abc.com",
        fname: "josh",
        lname: "ebrani",
        birthday: 07/10/1997,
        bio: "My website!",
        city: "New York",
        work: "Unemployed",
        school: "AA",
        gender: "Male",
        profilePicUrl: "assets/profilepics/josh.jpg",
        coverPicUrl: "assets/coverpics/josh.jpg"
      },
    },

    posts: {
      1: {
        id: 1,
        body: "First wall post!",
        wallId: 2,
        postAuthorId: 1,
      },
      
      2: {
        id: 2,
        body: "First news feed post!",
        postAuthorId: 2
      }
    },

    comments: {
      15: {
        id: 15,
        body: "You caught me :(",
        postId: 6,
        commentAuthorId: 2
      },
      26: {
        id: 26,
        body: "good call",
        postId: 11,
        commentAuthorId: 1
      }
    },

    friendships: {
      1: {
        id: 1,
        user1Id: 1,
        user2Id: 2
      },
    },
    
    friendRequests: {
      20: {
        id: 20,
        requesterId: 7,
        requesteeId: 28
      },
      50: {
        id: 50,
        requesterId: 14,
        requesteeId: 4
      }
    }
  },
  
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 10 }
}
```