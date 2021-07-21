# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a "Demo User" button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent games (by publish date).
    * So that I can easily log out to keep my information secure.



## Games
### READ Games
* As any user (logged in/out) I want to view  the 10 most recently published games
  * when I'm on `/`
    * So I can click on `/games/:gameId` to get to a particular game's page

* As any user, I want to view any specific game
  * When I'm on the `/games/:gameId` page
    * So I can view game details and reviews

* As any user, I want to view all games
  * When I'm on the `/games` page
    * So I can view all games



## Game Shelf
### UPDATE (add) Games
* As a logged in user, I was to add any specific game
  * When I'm on the `/games/:gameId` page
    * So I can add it to one of my shelves
### DELETE Games
* As a logged in user, I want to be able to remove a game from a shelf
  * When I'm on the `/shelves/:shelfId/` page
### READ Game Shelves
* As a logged in user, I want to view all of my game shelves
  * When I'm on the `/users/:userId/shelves` page
    * So I can view all games
### READ Game Shelf
* As a logged in user, I want to view a specific shelf with it's games
  * When I'm on the `/shelves/:shelfId` page
    * So I can view all games
### CREATE Game Shelf
* As a logged in user, I want to create a new shelf
  * When I'm on the `/users/:userId/shelves` page
### DELETE Game Shelf
* As a logged in user, I want to delete one of my shelves
  * When I'm on the `/shelves/:shelfId` page


## Reviews
### CREATE Review
* As a logged in user, I want to be able to submit a review for a game
  * When I'm on the `/games/:gameId` page
    * So I can give my flavorful opinion
### READ Reviews
* As a logged in user, I want to be able to view my reviews for all games
  * When I'm on the `/users/:userId/reviews` page
### UPDATE Review
* As a logged in user, I want to be able to edit one of my reviews for a game
  * When I'm on the `/reviews/:reviewId` page
### DELETE Review
* As a logged in user, I want to be able to delete one of my reviews a game
  * When I'm on the `/reviews/:reviewId` page
