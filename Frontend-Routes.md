* Root 
  - App 
    - `NavBar`
       - `NavLinks`
          - Logo
          - Home
          - MyRelationships
          - Search Bar
          - Friends
          - Profile 
    - [ Main Component ]
    - Footer


The following routes will be defined in the `App` file and fill render the `[Main Component]`. 
The `NavBar` is not rendered if the user has not logged in.

# If not logged in: 
* `/`
  - `SplashContent`
     - `JoinPrompt`
* `/login`
  - `LoginPrompt`

# If logged in: 
* `/users/:userId`
  - `UserReviews` 
  - `FriendList`
* `/relationships`
  - `relationships index`
* `/relationships/:relationship_id`
  - `RelationshipDefinition`
  - `RelationshipReviews`

