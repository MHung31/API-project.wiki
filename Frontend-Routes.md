This web app contains user-facing routes that a user can access and interact with.

### All Routes
Navigation bar is visible on all routes
* Shows Logo and Site name
* Shows profile button
  * Logged Out
    * Sign up modal
    * Log in modal
  * Logged in
    * Greets the user
    * Displays user email
    * Displays link to manage spots
    * Log out button

### `/`
* This page shows the landing page of all available spots
* `GET /`

### `/spots/:spotId`
* Displays the details of the spot
* Displays the reviews of the spot
* Allows users to post reviews for the spot
* `GET /spots/:spotId`
* `POST /spots/:spotId`

### `/spots/new`
* Create a spot form
* `POST /spots/new`

### `/spots/current`
* Displays current users created spots
* User can update or delete spots

### `/spots/:spotId/edit`
* User can update the spot information
* `PUT /spots/:spotId`


