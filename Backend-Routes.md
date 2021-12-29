## HTML 
* `GET /` - `StaticPagesController#root`

## API ENDPOINTS

### `users`
* `GET /api/users` - logged in page that diplays the users profile
* `GET /api/user/:id` - to a profile page 
* `PATCH /api/user/:id` - update a profile
* `POST /api/users` - sign up page
* `GET /api/user/:id/stats` - accumulates data from past reviews of relationships into an interactive bar graph

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `relationships`
* `GET /api/relationship/:id` - returns a relationship archetype (similar to a book) with relevant reviews listed underneath
* `GET /api/relationships`- returns relationship archetypes on a search

### `reviews`
* `GET /api/reviews` - returns all reviews ever posted
* `GET /api/user/reviewer_id/reviews` - returns reviews posted by a singular user
* `GET /api/review/:id` - returns a singular review (possibly with comments/replies to reviews)
* `POST /api/reviews` - creates a new review
* `PATCH /api/review/:id` - updates/edits an existing review
* `DELETE /api/review/:id` - removes a review