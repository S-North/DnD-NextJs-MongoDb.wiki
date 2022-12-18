GM Tracker uses [Nodejs](https://nodejs.org/) for the application, [Auth0](https://auth0.com/) for authentication & [MongoDB](https://www.mongodb.com/) for the database.
 
## Auth0
You should have a free Auth0 account ready before running the application. 
- Go to [Auth0](https://auth0.com/) to create the account
- Click the "Create an application" button in Getting Started
- Give the app a name e.g. GM-Tracker, then select "Single Page Web Application" and then click the "next" button
- Click on the "Settings" tab and fill out the following settings;
  - Allowed Callback URLs: http://localhost:3000/api/auth/callback
  - Allowed Logout URLs: http://localhost:3000