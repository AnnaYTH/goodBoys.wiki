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
        relationships: {
            1: {
                id: 1,
                relationship_type: 'President'
                relationship_definition: 'the elected head of a republic'  
                average_rating: 4.2
            },
            2: {
                id: 2,
                relationship_type: 'Mother'
                relationship_definition: 'a woman in relation to her child or children.'  
                average_rating: 5.0
            },
            3: {
                id: 2,
                relationship_type: 'Older Brother'
                relationship_definition: 'A male who is older than one or more of his siblings.'  
                average_rating: 1.1
            },
        },
        reviews: {
            1: {
                id: 1,
                authorId: 1,
                relationship_type: 1
                name: 'Barack Obama'
                body: "this is the review",
                rating: 5,
                createdAt: "date/time"
            },
            2: {
                id: 2,
                authorId: 1,
                relationship_type: 2
                name: 'Mommy Suh'
                body: "This is another review",
                rating: 5,
                createdAt: "date/time"
            },
            3: {
                id: 3,
                authorId: 1,
                relationship_type: 3
                name: 'Daddy Suh'
                body: "This is my favorite review",
                rating: 3
                createdAt: "date/time"
            }
        },
    session: {
        currentUserId: 1,
        relationshipReviews: [1, 2, 3]
    },
    errors: {
        login: ["This is not a valid username and/or password"],
        reviewSubmit: ["One of your fields is blank!"]
    }
}
```