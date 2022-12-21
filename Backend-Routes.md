## HTML
  `GET / StaticPagesController #root`

## API  Endpoints

### users
   + `GET /api/users/:userId` - show user information
   + `NEW  /api/users/new` -renders the "Sign Up" form
   + `POST /api/users` - sign up

### session
   + `GET    /api/session/new` -renders the "Sign In" form
   + `POST   /api/session`  -log in
   + `DELETE /api/session`  -log out

### listings

   + `GET   /api/listings `  - show all listings
   + `GET   /api/listings/:listing_id` - show a list
   + `POST  /api/users/:user_id/listings` - creates a list
   + `PATCH /api/users/:user_id/listings/:listing_id` - edit and update a list
   + `DELETE /api/users/:user_id/listings/:listing_id` - remove a list

###  appointments

   + `POST   /api/users/:user_id/appointments` -create a appointment under an user account
   + `PATCH  /api/users/:user_id/appointments/:appointment_id` - edit and update a existing appointment under an user account
   + `DELETE /users/:user_id/appointments/:id`   - destroy appointments


