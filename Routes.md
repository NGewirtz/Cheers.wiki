## HTML
* GET / StaticPagesController#root

## API Endpoints
* GET api/users - get users info for displaying checkins
* GET api/users/:id - get user info for profile
* POST api/users - sign up

***

* GET /api/checkins - get all checkins for pub
* POST /api/checkins - make new checkin
* PATCH /api/checkins/:id - update checkin
* DELETE /api/checkins/:id - delete checkin
* POST /api/checkins/:id/comments - create new comment
* POST /api/checkins/:id/cheers - cheers a checkin

***

* GET /api/beers - get all beers for beers index
* GET /api/beers/:id - get beer for show page
* Patch /api/beers/:id - update beer
* POST /api/beers - make new beer
* POST /api/beers/:id/wishlist_items - add beer to wishlist

***

* GET /api/breweries/:id - get brewery for show page
* POST /api/breweries - make new brewery
* Patch /api/breweries/:id - update brewery

***

* DELETE /api/comments/:id - delete comment
* DELETE /api/cheers/:id - remove a cheers
* DELETE /api/wishlist_items/:id - remove beer from wishlist

## Frontend Routes
* /homepage
* /login
* /signup

***

* /bar - checkin index
* /checkin/new - new checkin form
* /checkin/:checkinId - checkin show with comments

***

* /beers - beer index displayed by rating desc
* /beers/new - new beer form
* /beers/:beerId - beer show
* /beers/:beerId/edit - beer edit

***

* /brewery/:breweryId - brewery show
* /brewery/:breweryId/edit - brewery edit
* /brewery/new - new brewery form

***

* /profile/:userId - profile show
* /profile/:userId/edit - profile edit