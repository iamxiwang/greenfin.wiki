## HTML
  `GET / StaticPagesController #root`

## API  Endpoints

### users
   + `NEW  /api/users/new` (renders the "Sign Up" form)
   + `POST /api/users`(sign up)

### session
   + `GET    /api/session/new` (renders the "Sign In" form)
   + `POST   /api/session`  (log in)
   + `DELETE /api/session`  (log out)

### listings

   + `GET   /api/listings `  - index listings (filtered by data/params)
   + `GET   /api/listings/:id` - (show a list)
   + `POST  /api/listings` - (creates a list)
   + `PATCH /api/listings/:id` - (edit and update a list)
   + `DELETE /api/listings/:id` - (remove a list)
---

## Frontend Routes

   + `/`  splash page
   + `/listings/buy` - listings for sale and map
   + `/listings/new` - create a listing
   + `/listings/:listId` - show a list
   + `/listings/:listId/edit` - update a list

