# Frontend Routes

Components are organized:

+ `Root`
  - `App`
    * `NavBar` has search when logged in
    * (main component)

Following routes, defined in `App`, will render components below `NavBar`.

+ `/`
  - `Splash`
  - shows portfolio and watchlist when logged in

+ `/signup`
  - `SessionForm`

+ `/login`
  - `SessionForm`

+ `/securities/:securityId`
  - `SecurityShow` shows graph, news
  - `TradeForm`