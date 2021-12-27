```JS
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "david@gmail.com",
                name: "David Suh",
                joined: "December 2011"
            },
            2: {
                id: 2,
                email: "kkt@gmail.com",
                name: "Kin K T",
                joined: "December 1990"
            },
        },
        reviews: {
            1: {
                id: 1,
                authorId: 2,
                body: "this is the review",
                rating: 5,
                createdAt: "date/time"
            },
            2: {
                id: 2,
                authorId: 2,
                body: "This is another review",
                rating: 5,
                createdAt: "date/time"
            },
            3: {
                id: 3,
                authorId: 1,
                body: "This is my favorite review",
                rating: 3
                createdAt: "date/time"
            }
        },
    session: {
        currentUserId: 1,
        relationshipReviews: [9, 11, 15]
    },
    errors: {
        login: ["This is not a valid username and/or password"],
        reviewSubmit: ["One of your fields is blank!"]
    }
}
```