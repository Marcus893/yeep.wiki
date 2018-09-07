```js
# Sample State 

{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "pizza with delicious sauce",
        authorId: 11,
        businessId: 25
      },
      2: {
        id: 2,
        body: "best Mediterranean food in town ",
        authorId: 25,
        businessId: 83 
      },
      3: {
        id: 3,
        body: "skillful plumbing service, quick and cheap",
        authorId: 11,
        BusinessId: 4
      }
    },
    users: {
      11: {
        id: 11,
        username: "Danial B.",
        authoredReviewIds: [1, 3],
        imgUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        profileUrl: "http://odivj.djsfiu.com/"
      },
      25: {
        id: 25,
        username: "Cardi B.",
        authoredReviewIds: [2, 9, 98],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        profileUrl: "http://ifueo.ifjs.com"
      }
    },
    businesses: {
      9: {
        id: 9,
        title: "Holy Ground",
        rating: 4,
        business_info: "Takes Reservations Yes, Delivery No, Take-out Yes, Accepts Credit Cards Yes",
        hours: "5:30 pm - 1:00 am",
        body: "2: {
                     id: 2,
                     body: "best Mediterranean food in town ",
                     authorId: 25,
                     businessId: 83 
                                    }"
     }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```