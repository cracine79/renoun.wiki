# Backend Routes

## HTML

+ `GET /` = `StaticPagesController#FrontendIndex`

## API Endpoints

`users`
+ `GET /api/users/:id` - to display information about individual sellers
+ `POST /api/users` - sign up

`session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

`instruments`
+ `GET /api/instruments` - return relevant instruments (filtered by `data`/`params`)
+ `GET /api/instruments/:id` - return relevant instrument and related information
+ `POST /api/instruments` - create a new instrument listing (bonus MVP)
+ `PATCH /api/instruments/:id` - edit an instrument listing
+ `DELETE /api/instruments/:id` - remove an instrument listing

`watches`
+ `POST /api/watches` - follow an instrument listing
+ `DELETE /api/watches/:id` - unfollow an instrument listing

