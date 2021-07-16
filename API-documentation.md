## **GET /api/dashboard**

Example using url:

`http://localhost:3000/api/dashboard`

**Response:**

`{
    "message": "Welcome to learning!"
}`

## POST /api/dashboard/signup

Example using url:

`http://localhost:3000/api/dashboard/signup`

**Body:**

`{
    "UserName": "name",
     "Email": "email@gmail.com"
   }`

**Response:**

`{
    "data": "Added user successfully!"
}`

**Error:**

`{ error: "User already exist" }` OR `{ error: "UserName or Email is missing!" }`


## POST /api/dashboard/login

Example using url:

`http://localhost:3000/api/dashboard/login`

**Body:**

`{
         "Email": "email@gmail.com"
   }`

**Response:**

`{
    "token": <token>
}`

## GET /api/dashboard/user

Example using url:

`http://localhost:3000/api/dashboard/user`

**Header**

`{Authorization : Bearer <token>}`


**Response:**

`{ data:{userData:{
    "UserName": "name",
     "Email": "email@gmail.com"
}}, storedData: {
    "UserName": "name",
     "Email": "email@gmail.com"
} }`


## GET /api/dashboard/users

Example using url:
`http://localhost:3000/api/dashboard/users`


**Header**

`{Authorization : Bearer <token>}`


**Response:**

`{data:[{
    "UserName": "name",
     "Email": "email@gmail.com"
},
{
    "UserName": "name2",
     "Email": "email2@gmail.com"
}]
}`