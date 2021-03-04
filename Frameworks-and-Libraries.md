There is a lot to be decided regarding which frameworks and libraries to be used. These decisions will be listed here.

## Server
Since the group has previous experience with **Express** and there seems to be no outstanding advantage to any other framework in order to complete the application, the group has therefore chosen to use **Express**. 

### Authentication and Authorization
Since there is a requirement for user authentication and authorization the group has decided to use **JWT**. The tokens will passed to clients on login, and will after that be used by the client to authenticate/authorize against the server.

### Hashing
Storing plain text password is bad practice and could be a potential security and privacy risk. The group decided that passwords should be hashed, this will be done using **bcrypt.js**. **bcrypt** is a password hashing function that incorporates salt which adds an extra layer of security making the saved passwords resistant to rainbow table attacks.

### Database Communication
The server will communicate with a PostgreSQL database, therefore the group has decided to use the **node-postgres**-client (**pg**). This library has functionality that the group desires, like connection pooling, promises/async queries, prepared statements and transactions.

### Input Validation
The server will validate and sanitize the user's input whenever the user is allowed to freely write. Main reason for this is to reduce the risk of different attacks, such as XSS and SQL-injection. The library used for server-side-validation and sanitization will be **express-validator**. Express-validator has plenty of useful methods to validate and sanitize input data.

## Client
The group has previously worked in **React** and **React** has more than the capabilities needed to complete the application.

### Global State Management
The group decided to use **Redux** as it works well with React coupled with the fact that the group has previously worked with React-Redux.

### CSS
In order to quickly and effectively develop user friendly components the group has decided to use **Bootstrap** and **React-Bootstrap**.

### Communication with Server
The group has decided on using **axios** when sending HTTP requests from the client to the server. The group has previously worked with it and it's easy to use when sending asynchronous HTTP requests to REST endpoints.

## Testing
The group has decided to use **Jest** as testing framework. **Jest** works for testing of both Express and React applications, and there are well documented community [guides](https://jestjs.io/docs/en/testing-frameworks) for doing so.