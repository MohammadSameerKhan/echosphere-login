# EchoSphere Login

A login system for **EchoSphere**, a music streaming app concept. Implements a styled login page along with Google OAuth 2.0 authentication using Passport.js.

## Overview
The app serves a login page with email/password fields and a "Login with Google" option. Google authentication is handled via Passport's OAuth 2.0 strategy, redirecting users through Google's sign-in flow and returning their profile information on success.

## Components
- **`login.html`** — the login page UI, styled with a Spotify-inspired dark/green theme
- **`server.js`** — an Express server that:
  - Serves the login page
  - Handles Google OAuth 2.0 authentication via Passport.js
  - Displays the authenticated user's name and email on successful login

## Tech Stack
- Node.js, Express
- Passport.js (`passport-google-oauth20`)
- express-session for session handling

## Note
This repo is shared as a **reference implementation** of the login/authentication flow rather than a live, runnable demo — the associated Google OAuth client credentials have been retired. To run this yourself, you'd need to create your own OAuth client in Google Cloud Console and supply your own `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `SESSION_SECRET` as environment variables.

## Skills Demonstrated
- OAuth 2.0 authentication flow implementation
- Session management with Express
- Frontend/backend integration (static HTML served from an Express app)
