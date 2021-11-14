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
        author_id: 22,
        photo_url: "tesla_model_X.png",
        body: "This car is so fast!"
      },
      2: {
        id: 2,
        author_id: 22,
        photo_url: "tesla_model_3.png",
        body: "This is another fast car"
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 11,
        post_id: 1
        body: "This car is so fast!"
      },
      2: {
        id: 2,
        author_id: 22,
        photo_url: "tesla_model_3.png",
        body: "This is another fast car"
      }
    }
  }
}