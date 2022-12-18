GM Tracker uses [Nodejs](https://nodejs.org/) for the application, [Auth0](https://auth0.com/) for authentication & [MongoDB](https://www.mongodb.com/) for the database.
 
## Auth0
The application has the Auth0 components already integrated into it. You just need to supply some connection info to get it working.
You should get a free Auth0 account ready before running the application. 
- Go to [Auth0](https://auth0.com/) to create the account
- Click the "Create an application" button in Getting Started
- Give the app a name e.g. GM-Tracker, then select "Single Page Web Application" and then click the "next" button
- Click on the "Settings" tab and fill out the following settings;
  - Allowed Callback URLs: http://localhost:3000/api/auth/callback
  - Allowed Logout URLs: http://localhost:3000
  - Take a copy of the first 3 fields after the app name;
    - Domain, Client ID & Client Secret. You will need these later so save these in a text file.
- If you want to allow login via social accounts e.g. Google, Facebook, Apple, etc; Click on Authentication > Social in the left navigation and add the connections you want.

That's it for Auth0. If you have any issues setting this up, post in the Discussions area or ask in the Discord.

## MongoDB

You can [install a local copy of MongoDB](https://www.mongodb.com/try/download/community) on Linux if you wish, or run a [Docker](https://www.mongodb.com/compatibility/docker) but I recommend using the free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) service. 