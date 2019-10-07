# API Routes
This page describes the routes provided by the API.

Routes are noted by **\<http request type\> \<path\> (\<access\>)** for example **GET /example (Public)**

**\<access\>** can be Public or Private which describes whether an authentication token is required for that route.

Parameters are described as **/:parameter** which the route requires

## User routes: /api/u/*
The following are the routes contained in the user route.

### GET /current (Private)
This private route will retrieve information on the current logged in user. The information provided is:
* email: user email
* role: user role in the organization
* status: user application status
* date: date user registered

### POST /register (Public)
This public route will register the user using the required information provided in the POST body. The required information is specified in the User model.

### POST /login (Public)
This public route will log user in using the provided email and password in the POST body and return a Bearer token.
This is an example of the response:
```
{
    "success": true,
    "token": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVkMDZlOWI3OGUyNzM3MzY5Y2ZjOGIxZSIsImVtYWlsIjoibm92YWNjMUBtb250Y2xhaXIuZWR1IiwiaWF0IjoxNTcwNDc5MTYzLCJleHAiOjE1NzA0ODI3NjN9.CN7dnJLdBHi7Q5Isn8JRRwN_I3Ic5hgceiR0NilKpWg"
}
```

### POST /preregister (Public)
This route will preregister a user by adding them to the mailing list. It requires the email, firstName, lastName provided in the POST body and will use the MailChimp API key to access and add the user to the mailing list


### POST /changepw (Private)
This route will allow the user to change password. It requires a user to be logged in and the new password provided in the POST body. Front-end validation required for the password and repeated password to match. API will check if the new hash matches current hash and can return a 412 status with `{"samepassword": "The password needs to be different than your current"}` error.

## Profile routes: /api/p/*

### GET / (Private)
This route will return user's profile information.

### POST / (Private)
This route will update users' profile information provided the data in the POST body. The API provides the proper validation and will return errors if there are any along with a 400 status. If the user has all the fields filled out the `isComplete` flag will automatically set to true.

### GET /:user_id (Private)
This route returns a user's profile information given the user id as a parameter.
This route requires the user's role to be a `Director` or `Administrator`.

### DELETE / (Private)
Deletes current user and profile from database.

## Admin routes: /api/a/*
These routes are tools used by Directors and Organizers, or authorized apps.

### GET /stats (Private)
This route returns statistics on numbers of users.
This is a description of the response:

```
{
"numusers": describes the numbers of user registered in the database,
"numregistered": number of users who have completed their application,
"numparticipant": number of participants
}
```


