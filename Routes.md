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

### POST /changepw (Private)

## Profile routes: /api/p/*

### GET / (Private)

### POST / (Private)

### GET /:user_id (Private)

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


