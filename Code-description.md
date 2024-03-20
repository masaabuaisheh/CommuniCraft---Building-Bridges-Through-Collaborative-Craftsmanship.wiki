# We have in our code :
# 1. config folder
> ### - dbconnection.js
In this folder we have dbconnection.js file (MySQL Connection Module) : This code is for connecting to a MySQL database using MySQL library, The module exports a function (connectToDB) that we called to initiate the connection, and it provides feedback on the success or failure of the connection attempt through console logs.

# 2. middleware folder
### - middleware.js

**verifyToken**  
This code defines an 'authenticateJWT' middleware function for verifying JSON Web Tokens (JWT) in HTTP headers. It checks for the presence of a token and verifies its authenticity using a secret key. If the token is valid, it queries a database to ensure the token exists for a user. If successful, it attaches the decoded user information to the request object and calls the next middleware function. Otherwise, it returns appropriate error responses. The module also exports the JWT secret key for usage elsewhere in the application.

In addition to verifying JWTs, this middleware distinguishes between admin, user, and owner roles by assigning different permissions based on the token. This ensures that each person accessing the application is granted appropriate privileges. By utilizing the same verification method for all roles, the code maintains consistency and simplicity, while providing tailored access control based on the user's role within the system.

# 3. helpers folder
### - validation.js
This code defines validation middleware functions for user sign-up and login processes using the Express Validator library.

**For sign-up**, it checks that the name, email, bio, location, phone number, skills, username, and password fields are not empty or invalid. Additionally, it ensures the email is valid and normalized, and the password does not exceed a maximum length of 5 characters.

**For login**, it checks that the username and password fields are not empty, and the password does not exceed a maximum length of 4 characters.

These middleware functions help ensure data integrity and security by validating user input before processing it further in the application