# We have in our code :
# 1. config folder
> ### - dbconnection.js
In this folder we have dbconnection.js file (MySQL Connection Module) : This code is for connecting to a MySQL database using MySQL library, The module exports a function (connectToDB) that we called to initiate the connection, and it provides feedback on the success or failure of the connection attempt through console logs.

# 2. middleware folder
### - middleware.js
### > -verifyToken
This code defines an authenticateJWT middleware function for verifying JSON Web Tokens (JWT) in HTTP headers. It checks for the presence of a token and verifies its authenticity using a secret key. If the token is valid, it queries a database to ensure the token exists for a user. If successful, it attaches the decoded user information to the request object and calls the next middleware function. Otherwise, it returns appropriate error responses. The module also exports the JWT secret key for usage elsewhere in the application.