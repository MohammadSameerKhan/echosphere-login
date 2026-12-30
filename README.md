# EchoSphere login

A login page for EchoSphere, an idea for a music streaming app. The server is written with Express and lets you sign in with Google through Passport.js. After you sign in it shows your name and email. The email and password form is only a design and doesn't log you in.

- `login.html`: the page, in a dark green style inspired by Spotify
- `server.js`: serves the page and handles the Google sign-in

## Running it

The Google credentials I used are retired. Create your own OAuth client in Google Cloud Console and set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `SESSION_SECRET` as environment variables.
