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
This code snippet outlines a set of functions tailored for managing user profiles and project tasks within an Express.js application. It incorporates modules for validation, database connectivity, and token management. Key functionalities include updating profile details and retrieving profile information for users with the role of "Owner", along with adding new tasks to projects and updating existing tasks. Additionally, there's a feature to retrieve projects based on group size, restricted to "Owner" users. The code enforces role-based access control, ensuring that only "Owner" users can execute certain actions, thus enhancing authorization and security measures. Overall, this code provides robust functionality for handling user profiles and project tasks, catering specifically to users with the "Owner" role.

### - externalAPI-chatgpt.js
The provided code module contains a function called chatGPT which handles a POST request to an external API (https://chatgpt-api8.p.rapidapi.com/) using the request library. The function takes the request body from the incoming request, constructs the necessary options for the API call including headers and body, and makes the request. If successful, it returns the response from the external API; otherwise, it returns an internal server error.

### - material.js
This module consists of functions for managing materials within a project management system, including adding, retrieving, deleting, displaying available, and purchasing materials, ensuring user authentication and data integrity throughout the process.

### - userController.js
The code module provided comprises several functions dedicated to user authentication processes, covering registration, email verification, login, password reset, and logout functionalities. These functions are designed to securely manage user data within a database, employing bcrypt for password hashing and JWT for generating and managing authentication tokens. Notably, during the registration process, a unique verification token is generated for each user, which is then dispatched via email to facilitate email verification. Furthermore, certain functionalities, such as registration and login, are accessible only to authenticated users, ensuring enhanced security measures throughout the system.

# 5. routes
### - userRoute.js
This Express router defines various API endpoints for user authentication, user profile management, project management, material management, collaboration, task and comment management, and project administration, with middleware authentication using JWT tokens. These endpoints cover functionalities such as user registration, login, email verification, password reset, logout, project and user retrieval, project and user search, project showcasing, task and comment handling, material addition, retrieval, deletion, and purchase, as well as interaction with external APIs like OpenAI's GPT for chat functionality.

*  **/register:** Endpoint for user registration.
*  **/login:** Endpoint for user login.
*  **/verify-email:** Endpoint for verifying user email after registration.
*  **/reset-password:** Endpoint for resetting user password.
*  **/logout:** Endpoint for user logout.
*  **/showallprojects:** Endpoint to retrieve all projects (admin-only).
*  **/showalluser:** Endpoint to retrieve all users (admin-only).
*  **/deleteuser/:id:** Endpoint to delete a user by ID (admin-only).
*  **/updeteprofile/:id:** Endpoint to update a user's profile by ID (admin-only).
*  **/addOwner:** Endpoint to add a user as an owner (admin-only).
*  **/searchuser/:id:** Endpoint to search for a user by ID (admin-only).
*  **/searchproject/:id:** Endpoint to search for a project by ID (admin-only).
*  **/updeteprofileuser:** Endpoint to update a user's profile (user-only).
*  **/updeteprofileowner:** Endpoint to update an owner's profile (owner-only).
*  **/getowner:** Endpoint to retrieve owner profile (owner-only).
*  **/getadmin:** Endpoint to retrieve admin profile (admin-only).
*  **/addproject:** Endpoint to add a new project (admin-only).
*  **/getuser:** Endpoint to retrieve user profile (user-only).
*  **/addMaterial:** Endpoint to add material (admin-only).
*  **/getYourMaterial:** Endpoint to get materials added by the user (user-only).
*  **/deleteYourMaterial:** Endpoint to delete materials added by the user (user-only).
*  **/showAllVariableMaterials:** Endpoint to show all available materials (admin-only).
*  **/buyMaterial:** Endpoint to buy material (user-only).
*  **/projects:** Endpoint to get all projects (user-only).
*  **/projects/skill/:skillId:** Endpoint to get projects by skill (user-only).
*  **/projects/groupsize/:groupSize:** Endpoint to get projects by group size (user-only).
*  **/projects/:projectId:** Endpoint to get project details by ID (user-only).
*  **/projects/showcased:** Endpoint to get showcased projects (user-only).
*  **/projects/:projectId/comments:** Endpoint to get comments for a project (user-only).
*  **/projects/:projectId/tasks:** Endpoint to get tasks for a project (user-only).
*  **/users/:userId:** Endpoint to get user profile by ID (user-only).
*  **/users/:userId/skills:** Endpoint to get user skills by ID (user-only).
*  **/collaborators/:projectId:** Endpoint to find potential collaborators for a project (user-only).
*  **/projects/:projectId/tasks:** Endpoint to add a new task to a project (user-only).
*  **/projects/:projectId/comments:** Endpoint to add a comment to a project (user-only).
*  **/projects/:projectId/toggleShowcase:** Endpoint to toggle project showcase status (user-only).
*  **/projects/:projectId/tasks/:taskId:** Endpoint to update a project task (user-only).
*  **/chat:** Endpoint to interact with an external chatbot API.

# 6. .env
This repository relies on various environment variables for configuration, allowing customization of crucial settings for the application. These variables are utilized to establish connections, set ports, define the environment mode, and manage security-related aspects like JSON Web Token (JWT) secrets.

Included Environment Variables:

1. **DATABASE:** Specifies the name of the database used for the application. In this case, the database is named communicraft. This variable is essential for establishing a connection to the correct database instance where application data is stored.

2. **DATABASE_HOST:** Indicates the hostname or IP address of the database server. In this case, the application is configured to connect to a database server running on the local machine (localhost). This variable is crucial for specifying the location of the database server to establish a connection.

3. **DATABASE_USER:** Specifies the username used to authenticate with the database server. In this case, the username used for authentication is root. This variable is necessary for providing the credentials required to access the database and perform operations on it.

4. **DATABASE_PAEEWORD:** Specifies the password used to authenticate with the database server. In this case, the password is provided as an empty string, which means no password is set for the database user. However, in a production environment, it is highly recommended to set a strong password to secure the database.

5. **JWT_SECRET:** Specifies the secret key used for JSON Web Token (JWT) generation and validation. JWTs are used for authentication and authorization purposes in web applications. This secret key is used to sign JWTs during token generation and verify the integrity of tokens during validation. It is crucial for securely managing user sessions and ensuring that only valid tokens are accepted by the application.

# 7. index.js
Overall, this code sets up an Express.js application with middleware for handling requests, routing, and error handling. It establishes a connection to a database and defines routes for handling API requests related to user authentication and other functionalities.

1. **Environment Configuration:** The code uses the dotenv module to load environment variables from a .env file into process.env. This allows sensitive information such as API keys, database credentials, and other configurations to be securely stored and accessed within the application.

2. **Dependencies:** The code imports necessary modules such as express, cors, and body-parser using require() statements. These modules are essential for building and configuring the Express.js application, enabling cross-origin resource sharing (CORS), and parsing request bodies.

3. **Database Connection:** The code imports a database connection configuration from ./config/dbconnection. This file likely contains code to establish a connection to the database using a library like mongoose or sequelize.

4. **Express App Setup:** The code initializes an Express.js application by calling express() and assigning it to the variable app. Middleware functions are then applied to the app using app.use() to handle JSON parsing, URL-encoded body parsing, and CORS.

5. **Route Setup:** The code imports route handlers from ./routes/userRoute and mounts them under the /APIS prefix using app.use(). This means that routes defined in userRoute will be accessible under the /APIS URL path.

6. **Error Handling Middleware:** An error handling middleware function is defined using app.use() to catch any errors that occur during the request-response cycle. This middleware function receives errors as parameters, sets the HTTP status code and error message, and sends a JSON response with the error details.

7. **Server Start:** The code listens on port 4400 for incoming HTTP requests using app.listen(). Once the server starts successfully, a message is logged to the console indicating that the server is running and listening on port 4400.

