# Backend Routes
## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
`users`
+ `GET api/users` returns net worth, buying power

`session`
+ `POST /api/session` log in
+ `DELETE /api/session` log out

`securities`
+ 'GET /api/securities` returns relevent security (from search)
+ 'GET /api/securities/:id` returns security

`watches`
+ 'GET /api/watches` returns watchlist
+ `POST /api/watches` add to watchlist
+ `DELETE /api/watches` remove from watchlist

`trades`
+ 'GET /api/trades` trade history
+ `POST /api/trades` make a trade