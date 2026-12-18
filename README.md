# DevTinder · Node.js API

[![DevTinder](https://raw.githubusercontent.com/ncharanaraj/ncharanaraj/main/DevTinder.png)](https://devtinder.website/)

[Live demo](https://devtinder.website/) · Sign in to browse profiles, connect and chat.

Express and MongoDB power the [DevTinder React client](https://github.com/ncharanaraj/devTinder-web). The server handles account sessions, developer profiles, connection requests, a discovery feed and chat.

## Local setup

Use a current Node.js LTS release, npm and an isolated MongoDB database. Install dependencies with `npm ci`. Create an untracked `.env` file in the repository root with these settings.

```dotenv
PORT=3000
DB_CONNECTION_SECRET=mongodb://127.0.0.1:27017/devtinder_local
JWT_SECRET=
RAZORPAY_KEY_ID=
RAZORPAY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
AWS_ACCESS_KEY=
AWS_SECRET_ACCESS_KEY=
```

Set a unique local JWT secret. Configure Razorpay test credentials before startup because the payment client is initialized when the routes load. Use sandbox services and synthetic accounts only. The server starts a scheduled email job, so keep production credentials and real user data out of local testing.

Start MongoDB, run `npm start`, then launch the [web client](https://github.com/ncharanaraj/devTinder-web) at http://localhost:5173. The HTTP server starts after the database connection succeeds.

## Code guide

- [Entry point](src/app.js) wires Express, cookie parsing, CORS, scheduled jobs and Socket.IO together.
- [Authentication](src/routes/auth.js) and [session middleware](src/middlewares/auth.js) handle sign-in and protected requests.
- [Request routes](src/routes/request.js) and the [connection model](src/models/connectionRequests.js) handle the relationship between two accounts.
- [Socket events](src/utils/socket.js) support live messages. [Chat routes](src/routes/chat.js) provide conversation history.

## Manual verification

With two disposable local accounts, sign in, send and review a request, then confirm the accepted connection appears for both accounts. Send a message, reload the conversation and verify the history. The package currently has no automated test command.
