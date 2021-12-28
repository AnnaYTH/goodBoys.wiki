* Root 
  - App 
    - `NavBar`
       - `NavLinks`
          - Logo
          - Home
          - My Books
          - Home
          - Browse
          - Community 
          - Search Bar
          - Notification Bell
          - Discussions
          - Inbox
          - Friends
          - Profile 
    - [ Main Component ]
    - Footer


The following routes will be defined in the `App` file and fill render the `[Main Component]`. 
The `NavBar` is not rendered if the user has not logged in.

# If not logged in: 
* `/`
  - `SplashContent`
     - `Join Prompt`
* `/login`
  - `Login Prompt`

# If logged in: 
* `/users/:userId`
  - `profile banner`
  - `user info - asl, birthday, date joined`
  - `user reviews` 
  - `user recent updates`
  - `current friend challenge` 
  - `year in friends`
  - `friend list`
  - `quotes`
* `/relationships`
  - `relationships index`
* `/relationships/:relationship_id`
  - relationship definition
  - relationship reviews
* `users/:userId/stats`
  - each year's progress bar
  - details
  - relationships sorted by rating
  - two highlighted relationships (first of the year and last of the year)
