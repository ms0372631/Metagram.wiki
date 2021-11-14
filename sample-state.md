```
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "when_pigs_fly21",
        emails: "when_pigs_fly21@gmail.com",
      },
      22: {
        id: 22,
        username: "elon_mask14",
        emails: "elon_mask14@gmail.com",
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: 22,
        photoUrl: "tesla_model_X.png",
        body: "This car is so fast!"
      },
      2: {
        id: 2,
        authorId: 22,
        photoUrl: "tesla_model_3.png",
        body: "This is another fast car!"
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 11,
        postId: 1
        body: "This car is so fast!"
      },
      2: {
        id: 2,
        authorId: 22,
        postId: 1,
        body: "Wow, I can't believe this is real!"
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 2,
        postId: 1
      },
      2: {
        id: 2,
        userId: 1,
        commentId: 2
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 22 }
}