# HTML
* GET  `/StaticPagesController#root`
# API Endpoints
## users
* GET  `/api/users/:user_id` - returns the user information (host or user). 
* POST  `/api/users` - sign up
## **session**
* POST  `/api/session` - log in
* DELETE  `/api/session` - log out
## **spots**
* GET  `/api/spots` - returns relevant list of spots
* GET  `/api/spots/:id` - returns spot page
* POST  `/api/spots` - creates a spot
* PATCH  `/api/spots/:id` - edit a spot
* DELETE  `/api/spot/:id` - delete spot
## **reviews**
* GET  `/api/spots/:spot_id/reviews` - returns all reviews for the current spot
* POST  `/api/spots/:spot_id` - creates review 
* DELETE  `/api/spots/:spot_id/reviews/:review_id` - deletes review