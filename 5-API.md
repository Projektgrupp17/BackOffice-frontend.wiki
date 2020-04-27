## API documentation
This site gives the information regarding the api's that is used in this application.

### BackOffice-backend
Is the api that handles the orders and history.
The endpoint for this api is the following:
* /advert/add
* /advert/delete
* /order/add
* /order/history

This api is locked behind a JWT lock.

### Auth 
Is the api that provides the JWT tokens for the application thus allowing the user to access the BackOffice-backend.