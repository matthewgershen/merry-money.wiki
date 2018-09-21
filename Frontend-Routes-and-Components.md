Our components are organized as follows:

* Root
* * App
* * * NavBar
* * * * Search
* * * Splash Page
* * * Login
* * * Signup
* * * Watchlist
* * * * Chart
* * * Transaction
* * * StockContainer
* * * * Chart
* * * * Stock Info
* * * * News
* * * Portfolio
* * * * News

The following routes, defined in App, will render components below NavBar

* / (when not logged in)
`splash`

* / (when logged in)
`navbar`
`search`
`portfolio chart`
`Watchlist container`


* /login
`login form`

* /signup
`signup form`


* /stocks/:id
`price chart`
`transaction form`
`company info container`
`company about`
`company news`
