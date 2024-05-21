# Backend Routes

## HTML

+ `GET /` = `StaticPagesController#FrontendIndex`

## API Endpoints

`users`
+ `GET /api/user/:id` - to display information about individual sellers
+ `POST /api/users` - sign up

`session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

`instruments`
+ `GET /api/instruments` - return relevant instruments (filtered by `data`/`params`)
+ `GET /api/instrument/:id` - return relevant instrument and related information
+ `POST /api/instrument` - create a new instrument listing (bonus MVP)
+ `PATCH /api/instrument/:id` - edit an instrument listing
+ `DELETE /api/instrument/:id` - remove an instrument listing

`follows`
+ `POST /api/follows` - follow an instrument listing
+ `DELETE /api/follows/:id` - unfollow an instrument listing

