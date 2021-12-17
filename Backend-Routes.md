## HTML 
* `GET /` - `StaticPagesController#root`

## API ENDPOINTS

### `users`
* `GET /api/users` - logged in page that diplays the users profile
* `POST /api/users` - sign up page

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `relationships`
* `GET /api/relationship/:id` - returns a relationship archetype (similar to a book) with relevant reviews listed underneath
* `GET /api/relationships`- returns relationship archetypes on a search

### `reviews`
* `GET /api/review/:id` - returns a singular review (possibly with comments/replies to reviews)