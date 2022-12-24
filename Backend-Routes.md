## HTML
  `GET / StaticPagesController #root`

## API  Endpoints

### users
   + `GET /api/users/:user_id` - show user information
   + `NEW  /api/users/new` -renders the "Sign Up" form
   + `POST /api/users` - sign up

### session
   + `GET    /api/session/new` -renders the "Sign In" form
   + `POST   /api/session`  -log in
   + `DELETE /api/session`  -log out

### listings

   + `GET   /api/listings `  - show all listings
   + `GET   /api/listings/:listing_id` - show a list
   + `POST  /api/listings` - creates a list
   + `PATCH /api/listings/:listing_id` - edit and update a list
   + `DELETE /api/listings/:listing_id` - remove a list

###  tours- currentUser has to match the author_id

   + `POST   /api/appointments` -create a appointment under an user account
   + `PATCH  /api/appointments/:appointment_id` - edit and update a existing appointment under an user account
   + `DELETE /appointments/:id`   - destroy appointments

### agents

   + `GET   /api/agents/:agent_id`  - show an agent


