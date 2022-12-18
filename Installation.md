GM Tracker is a NextJS/React app and uses [Nodejs](https://nodejs.org/) for the package management, [Auth0](https://auth0.com/) for authentication & [MongoDB](https://www.mongodb.com/) for the database.
 
## Configure Auth0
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

## Configure MongoDB

You can [install a local copy of MongoDB](https://www.mongodb.com/try/download/community) on Linux if you wish, or run a [Docker](https://www.mongodb.com/compatibility/docker) but I recommend using the free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) service.

## Download the Code

You will need to clone or download and unzip this Github repository to your local machine.

`git clone https://github.com/S-North/DnD-NextJs-MongoDb.git gm-tracker`

Then change into the project directory;
`cd gm-tracker`

## Install NodeJS & Project Depencencies

- [Install NodeJS](https://nodejs.org/) if you don't already have it installed.
- Install the project dependencies `npm i`

## Set the Project Environment Variables
You now need to supply the app with the configuration details for Auth0 and MongoDB.
- Open the project in your text editor or IDE e.g. VS Code
- create a new file in the root of the directory called .env.local
- copy the following entries into the file;

```
MONGODB_URI=''
MONGODB_DB='development'
AUTH0_BASE_URL='http://localhost:3000'
AUTH0_CLIENT_ID='<insert your AUTH0 Client ID>'
AUTH0_CLIENT_SECRET='<insert your AUTH0 Client Secret>'
AUTH0_ISSUER_BASE_URL='<insert your AUTH0 Domain>'
AUTH0_SECRET=''
```
- for the AUTH0_SECRET, run the following command in your terminal/cmd `openssl rand -hex 32`

- Save the file

## Run the Application
- from your terminal, make sure you are in the root of the project folder;
  - `cd gm-tracker`
- run the following command `npm run dev`
You should see something like the following output (the path to the .env file will be different on your computer);
```
ready - started server on 0.0.0.0:3000, url: http://localhost:3000
info  - Loaded env from /path/to/project/folder/gm-tracker/.env.local
wait  - compiling...
event - compiled client and server successfully in 1915 ms (248 modules)
```

If everything has gone right you should be able to open the site in your browser at [http://localhost:3000](http://localhost:3000)

To check everything is working, click the "Log In" button on the home page.
Try to create a campaign and save it to see if the database connection is working.

## Any Problems...

