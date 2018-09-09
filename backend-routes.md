# Backend Routes

## HTML
  * `GET /`  `StaticPagesController#root`

## API Endpoints
  ### users

  * `GET /api/users` - returns the user information of displayed reviews and for the User Search feature
  * `POST /api/users` - sign up
  ### session
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
  ### reviews 
  * `GET /api/reviews` - returns relevant reviews (filtered by data/params)
  * `GET /api/reviews/:id` - returns review 
  * `POST /api/reviews` - creates a review
  * `PATCH /api/reviews/:id` - edit a review
  * `DELETE /api/reviews/:id` - delete a review
  ### businesses
  * `GET /api/businesses` - returns relevant businesses (filter by data/params)
  * `GET /api/businesses/:id` - returns business
