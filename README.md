# Birthday Website
**Website Link** _https://christabirthdays.netlify.app/index.html_

A multi-page birthday website built as a present for a friend, with mini-games, live leaderboards and shared memories.
**Note:** Supabase is disabled currently for this project to protect from attacks, as a result many features/functions mentioned below cannot be demonstrated from the link above.
## Features

| Feature | What it does |
|---|---|
| Mini-games | Playable games |
| Realtime leaderboards | Scores update live |
| Sticky notes wall | A shared wall for notes |
| Animated timelines | Moments shown in order |
| Polaroid gallery | Photos in a polaroid style |
| Dark mode | Alternate colour theme |
| Admin panel | Restricted area behind Netlify Edge Functions |

## Tech stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Supabase (database and realtime)
- **Hosting:** Netlify
- **Server-side logic:** Netlify Edge Functions

## How it works

```mermaid
flowchart LR
    V[Visitor] --> S[Static pages on Netlify]
    S <--> DB[(Supabase)]
    A[Admin] --> E[Netlify Edge Functions]
    E --> P[Admin panel]
```

## Getting started

### Prerequisites

- A [Supabase](https://supabase.com) project
- [Node.js](https://nodejs.org) and the Netlify CLI (`npm install -g netlify-cli`)

### 1. Clone

```bash
git clone [https://github.com/EbenDoesCoding/birthday_surprise.git]
cd [birthday_surprise]
```

### 2. Set up Supabase

1. Create the tables
2. Enable **Row Level Security (RLS)** on every table and add the policies the site needs.
3. Enable Realtime for the leaderboard table(s).
4. Add your project URL and anon key.

### 3. Set environment variables

In Netlify, under your site's environment variables:

| Variable | Purpose |
|---|---|
| [ADMIN SECRET NAME] | Protects the admin panel |

### 4. Run locally

```bash
netlify dev
```

`netlify dev` runs Edge Functions locally. A plain static server does not.

### 5. Deploy

```bash
netlify deploy --prod
```

## Project structure

```text
.gitignore
README.md
assets/audio/Amsham _ Lyrics _ Aksomaniac ft. MHR, Bhumi, Circle Tone [aqerUe-kfl4].mp3
assets/images/242B93AC-62EA-47FA-BF73-0F95311CF70B.jpg
assets/images/66473f55-29d7-49a4-8b80-1efcbfc5fbcc.jpg
assets/images/66f92911-fe5d-4a5e-bcfa-59e9d3edf7e6.jpg
assets/images/IMG_1420.JPG
assets/images/IMG_1452.JPG
assets/images/IMG_1660.JPG
assets/images/IMG_1954.jpg
assets/images/IMG_1955.jpg
assets/images/IMG_1956.JPG
assets/images/IMG_1957.jpg
assets/videos/2C360CF8-8DDB-4BBB-9D50-B9CFFA81136C.MP4
assets/videos/9EC4ABC4-6FE9-4BD5-9458-7A1C84E2D5A9.MP4
birthday.html
css/birthday.css
css/globals.css
css/login.css
css/visitor.css
index.html
visitor.html
```

## Security

- The Supabase **anon key** is public by design. RLS is what protects the data.
- Check admin access in the Edge Function, not only in browser code.

## Troubleshooting

| Symptom | Check |
|---|---|
| Reads return nothing, or writes fail | RLS policies for that table and operation |
| Login state disappears | `sessionStorage` is cleared when the tab closes; `localStorage` persists |
| JSON parse error after a successful request | A `204 No Content` response has no body to parse |
| Works locally, fails when deployed | Netlify environment variables and deploy logs |

## What I learned

- Writing and debugging RLS policies
- Choosing between `sessionStorage` and `localStorage` for auth
- Handling empty `204` responses
- Working around Netlify deployment quirks

## Author

**Eben** ([@BenDoesCoding](https://github.com/BenDoesCoding))
