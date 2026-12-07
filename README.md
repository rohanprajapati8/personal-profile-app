# Personal Profile App

My solution to the freeCodeCamp **Back-End Development and APIs** certification project
[Build a Personal Profile App](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9/lab-personal-profile-app/lab-personal-profile-app).

An Express server on port `3000` with three text routes and one JSON API route.

| Route | Response |
| --- | --- |
| `GET /` | `Welcome to Camper Bot's homepage!` |
| `GET /hobbies` | `I cycle, go boating, and play guitar.` |
| `GET /skills` | `JavaScript, Node.js, and Express.js!` |
| `GET /api/profile` | `{ "name": "Camper Bot", "hobbies": ["cycling", "boating", "guitar"], "skills": ["JavaScript", "Node.js", "Express.js"] }` |

## Run it

```bash
npm install
npm start
```

Then open http://localhost:3000.

## How it was built

Built with the freeCodeCamp course runner (Local Setup, `freeCodeCamp/back-end-development-and-apis`); all project tests pass.
