# User-Auth routes
## `/login`
### Log in page
The page displays a log in form
* `GET /login`
* `POST /login`

## `/demo`
### Demo User Login
This allows a user to login as a demo user
* `POST /demo`

## `/signup`
### Sign up page
This page displays a signup form
* `GET /signup`
* `POST /signup`

## `/logout`
### Logout User - Button
This logs the user out and redirect to '/'
* `POST /logout`

***

# Root
##`/`
This page displays the 10 most recently published games and other fun stuff (maybe).
* `GET /`

# About
## `/about`
This page displays information on the creators
* `GET /about`

# Games
## `/games`
This page displays all games
* `GET /games`

This page displays a specific game with game info and reviews
* `GET /games/:gameId`

Logged in users can submit a review for a particular game, review page will update dynamically
* `POST api/games/:gameId/reviews`


# Game Shelf
## `/shelves`

This page displays a specific shelf for a user with its games.
* `GET /shelves/:shelfId`

This page displays all shelves for a user
* `GET /shelves`

Logged in users can add a specific game to a specific shelf. List of user's current shelves will be shown dynamically.
* `POST api/shelves`

Logged in users can create a shelf
* `POST /shelves`

Logged in users can delete a game from their shelf
* `POST games/:gameId/delete`

Logged in users can delete a shelf
* `POST /shelves/:shelfId/delete`



# Reviews
## `/reviews`
This page displays all of a logged in user's reviews
* `GET /reviews`

This page displays a specific review for a logged in user
* `GET /reviews/:reviewId`

Logged in users can update a review
* `POST /reviews/:reviewId/edit`

Logged in users can delete a review
* `POST /reviews/:reviewId/delete`


# Search
## `/search`
This allows a user to search for a game and renders the results
* `POST /search`

