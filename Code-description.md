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

# 4. controllers
### - admin.js
This code module contains various functions to manage user authentication, user data, and project management within the application. Functions such as retrieving all projects or users, deleting users, updating user profiles, registering new users, and adding projects are included. Access to these functionalities is restricted to admin users only, ensuring proper data management and access control within the application.

### - user.js
This module encompasses various functions tailored for user interaction within the application. It facilitates profile management, project exploration, collaboration, and task management. Users with the role "User" can update their profiles, access project details, find collaborators, manage tasks, and engage with project-related comments. These functions ensure a seamless user experience, enabling users to efficiently navigate through the platform's features and contribute to collaborative projects. Access to these functionalities is restricted to users with the designated role, ensuring data integrity and security within the system. 

### - owner.js
This module comprises functions tailored for profile management specifically designed for users with the role "Owner" within the application. The 'updeteprofileowner' function allows owners to update their profiles by modifying attributes such as name, email, bio, location, phone number, and skills. Upon successful profile update, it sends a response indicating the success status. Additionally, the 'getowner' function retrieves the profile details of the owner currently logged in, ensuring data integrity and user authentication. Access to these functionalities is restricted to users with the designated role "Owner," maintaining data security and user privacy within the system.

### - externalAPI-chatgpt.js
The provided code module contains a function called chatGPT which handles a POST request to an external API (https://chatgpt-api8.p.rapidapi.com/) using the request library. The function takes the request body from the incoming request, constructs the necessary options for the API call including headers and body, and makes the request. If successful, it returns the response from the external API; otherwise, it returns an internal server error.

### - material.js
This module consists of functions for managing materials within a project management system, including adding, retrieving, deleting, displaying available, and purchasing materials, ensuring user authentication and data integrity throughout the process.

### - userController.js
The provided code module contains functions for user authentication, including registration, email verification, login, password reset, and logout. These functions interact with a database to handle user data securely, utilizing bcrypt for password hashing and JWT for authentication tokens. Additionally, the registration process generates a verification token, which is sent to users via email for email verification. Access to certain functionalities, such as registration and login, is restricted to authenticated users.

