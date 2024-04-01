# Platform Name: [Building Bridges Through Collaborative Craftsmanship]
CommuniCraft Monitoring and Reporting Platform 

# Objective:
We aim to build a backend API for "CommuniCraft," a collaborative craft platform connecting users through hands-on creation. Our API will support features like project libraries, skill matching, collaborative planning, and resource sharing. Integration with external APIs will enhance data accuracy, while mandatory features include CRUD operations, comprehensive API documentation, user privacy measures, roles management, and error handling/logging functionalities. Our goal is to foster community engagement and creativity while ensuring a seamless user experience in collaborative craftsmanship.

# Key Features:
## Core Features

### - Project Library: 
A curated collection of craft projects ranging from beginner to advanced, categorized by skills, materials, and group size.
### - Skill Matching: 
Users create profiles showcasing their craft skills and interests, facilitating connections with others seeking collaborators.
### - Collaborative Planning: 
Integrated communication tools and project planning features  allow teams to coordinate, share ideas, and assign tasks.
### - Resource Sharing: 
Users can list available materials and tools, promoting resourcefulness and reducing individual costs.
### - Showcase and Sharing: 
The platform facilitates sharing finished projects, fostering  community engagement, and inspiring others.

## Additional Feature -User Authentication and Password Management

### - User Registration:
The register function handles user registration by validating input data, generating a random verification token, hashing the user's password, inserting user data into the database, and sending a verification email containing the token.
### - Email Verification:
The verifyEmail function verifies the user's email by updating the database with a verification message upon receiving a valid verification token via a query parameter.
### - Logout:
The logout function invalidates the user's session token stored in the database upon logout, ensuring secure session management.
### - User Login:
The login function handles user login by authenticating the user's credentials against the stored password hash, generating a JWT token upon successful authentication, updating the user's token and login status in the database, and sending back the token to the client for further authenticated requests.
### - Password Reset:
The resetPassword function facilitates password reset functionality by generating a new random password, hashing it, updating the password hash in the database, and sending the new password to the user's email for further access.


# Technical Details:
## - Framework: Nodejs.
The application is built using Node.js as its runtime environment, providing a solid and scalable framework for server-side software development. Furthermore, a number of libraries improve the codebase's effectiveness and functionality:

**- Express:** A web application framework for Node.js that simplifies the process of building robust and scalable APIs.

**- MySQL:** A widely-used relational database management system (RDBMS) known for its efficiency in handling structured data through SQL queries.

**- Nodemon:** A utility that monitors for changes in the codebase and automatically restarts the server, streamlining the development process.

**- request:** Simplifies HTTP request handling in Node.js applications, providing a more user-friendly interface compared to Node's built-in http module.

**- jsonwebtoken:** Facilitates the generation and verification of JSON Web Tokens (JWT), enabling stateless authentication mechanisms.

**- bcryptjs:** Facilitates secure password hashing, enhancing user data protection within the application.

**- body-parser:** Parses incoming request bodies in a middleware, simplifying data extraction from HTTP requests.

**- dotenv:** Manages environment variables from a '.env' file, ensuring sensitive configuration data remains secure and separate from code.

**- cors:** Middleware for enabling Cross-Origin Resource Sharing (CORS) in Node.js applications, allowing secure communication between different domains.

**- Nodemailer**: Integrates email sending functionality into the application, facilitating communication with users via email. This enables features such as email verification, password reset, enhancing user engagement and experience. Nodemailer's flexible API and support for various email services make it a versatile tool for handling email communication within Node.js applications.

## - Database: MYSQL
The application employs MySQL, a popular relational database system, to manage its data. MySQL offers a structured approach to storing and querying data through tables and SQL queries, providing scalability and reliability for data storage needs.

## - External API Integration
The application integrates the ChatGPT API for advanced natural language processing capabilities, enabling intelligent conversation generation and understanding. This integration enhances user interaction and provides a more sophisticated user experience.

## - APIs: REST API
The application's APIs are designed in accordance with the Representational State Transfer (REST) principles. A standardized method of communication between various software systems is offered via RESTful APIs. Stateless client-server communication is emphasized in this architecture, which improves scalability and maintainability.

## - Version Control: Git
Git is utilized as the version control system for the project. It enables effective tracking of changes made to the source code over time, streamlining collaboration among developers.

## - Collaboration Tools: Github
GitHub serves as the collaboration platform for the development team. It leverages the Git version control system and provides additional features such as issue tracking, project management, and pull requests. GitHub enhances team coordination, allowing developers to work collaboratively, review code changes, and manage the project's lifecycle effectively.


## - Collaboration Tools: Postman
https://warped-trinity-4179.postman.co/workspace/My-Workspace~49674475-4d3b-4797-8422-ef80bd57b492/collection/33650795-fac5618d-21bc-4968-a379-a4ae2ba24122?action=share&creator=33650795






















