# Study Locker

Sign-up and sign-in with bcrypt-hashed passwords and a JWT in an HTTP-only cookie, and a list of study goals that only its owner can see.

**Live app:** PASTE YOUR RENDER LINK HERE

**Built for:** Workora Full Stack Development, Task 6 (User Authentication & JWT)

![Screenshot of the app](screenshot.png)

## What it does

- Create an account and sign in; passwords are stored only as bcrypt hashes
- A signed JWT in an HTTP-only, SameSite cookie that ends after one hour
- Protected routes: requireAuth checks the token before they run
- Each person sees and changes only their own goals
- Sign-in pauses after five wrong passwords; sign out, or delete your account
- A Postman collection in postman/ that tests the whole flow

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Copy .env.example to .env and put a long random secret in it (the guide, Step 2).
4. Run `npm run dev` and open http://localhost:3000.
5. To delete every account and goal, stop the server and run `npm run reset`.

## API

| Method | Address | What it does |
|---|---|---|
| POST | /api/auth/register | Creates an account from `{ name, email, password }` and signs in. 201, 400 or 409 |
| POST | /api/auth/login | Signs in with `{ email, password }`. 200, 400, 401 or 429 |
| POST | /api/auth/logout | Signs out: clears the cookie. 204 |
| GET | /api/auth/me | Who is signed in, and when the sign-in ends. 200 or 401 |
| DELETE | /api/auth/me | Deletes the account and its goals. 204 or 401 |
| GET | /api/goals | Your goals, newest first. 200 or 401 |
| POST | /api/goals | Adds `{ text }`. 201, 400 or 401 |
| PATCH | /api/goals/:id | Ticks or unticks a goal: `{ done }`. 200, 400, 401 or 404 |
| DELETE | /api/goals/:id | Removes one of your goals. 204, 401 or 404 |

Every error comes back as JSON: `{ "error": "what went wrong" }`.

## How I checked it

- `npm run check` runs check-api.mjs against the running server (add a URL to test the live app).
- WRITE ONE OR TWO LINES ON WHAT ELSE YOU TESTED BY HAND.

## What this project taught me

WRITE TWO OR THREE SENTENCES IN YOUR OWN WORDS: WHAT WAS NEW, WHAT WAS HARD, WHAT YOU WOULD DO NEXT.
