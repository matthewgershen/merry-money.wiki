Our components are organized as follows:

* Root
* * *App
* * * NavBar
* * * (main component goes here)

The following routes, defined in App, will render components below NavBar

* / (when not logged in)
`splash`

* / (when logged in)
`navbar`
`search`
`portfolio chart`
`Watchlist container`
`Watchlist item`

* /login
`login form`

* /signup
`signup form`

* /collections/:collectionsliceid (filtered based on collections)
`stock index`

* /stocks/:id
`price chart`
`transaction form`
`company info container`
`company about`
`company collections`
`company news`
`company analysis`
`company earnings`
`company history`