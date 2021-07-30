# API-Routes

This web app uses the following API routes to dynamically update the page.

## Add Game to Shelf
Logged in users can add a specific game to a specific shelf, the page will show a list of the user's shelves so they can pick a shelf to add the game to.
* `POST /api/shelves`
* `POST /api/shelves/:shelfId/games/:gameId`

## Create Review
Users can submit a review on a game page and the page will update dynamically with the new review.
* `POST /api/games/:gameId/reviews`

## Dynamic Search
Search will come up in a drop down with suggested results
* `POST /api/games`
