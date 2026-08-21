# Project Winter Moon

A full-stack authentication and landing-page prototype combining a React interface with a lightweight Flask backend.

## Overview

Project Winter Moon explores a responsive onboarding experience with navigation, login, contact, and welcome views. The React client manages form state and routing, submits authentication requests to the backend, displays validation errors, and stores basic session information in browser storage.

## Features

- Responsive React navigation
- Client-side routing between landing, login, and contact views
- Bootstrap-powered login modal
- Controlled username and password form inputs
- Authentication requests using JSON
- User-facing error handling
- Browser storage for authenticated-user state
- Lightweight Flask server and template entry point

## Technology

- React
- React Router
- React Bootstrap
- JavaScript
- CSS
- Python
- Flask
- Flask-Bootstrap

## Architecture

```text
React interface
      |
      | JSON authentication request
      v
Flask application
      |
      v
Authentication response and client state
```

## Running the React Client

```bash
cd winter_moon
npm install
npm start
```

## Project Status

This repository is a prototype. Before production use, password fields should use the correct secure input type, authentication should be implemented server-side with protected sessions or tokens, and application secrets should be supplied securely rather than committed to source control.
