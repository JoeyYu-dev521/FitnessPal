# Captain's Log Fitness Prototype

A mobile-first static web prototype for fitness, BMI, nutrition coaching, weekly training targets, indoor basketball zone tracking, and daily gamified encouragement.

## Persona assumptions

- 58-year-old male
- Prior knee injury
- Beginner upper-body strength experience
- Pescatarian: seafood allowed; no red meat, chicken, or turkey
- Likes Star Trek, Godzilla, King Kong, and Marvel-style humor
- Needs encouragement without alert fatigue

## Features in this prototype

- Mobile-first responsive dashboard
- Weekly progress vs longevity-inspired target
- Strength, Zone 2, Zone 3/4, and mobility tracking
- Indoor basketball zone trend chart
- BMI and weight trend charts
- Food coaching with tuna sandwich upgrade example
- Inflammation-support and gut/mood awareness modules
- Daily-style badge system with playful names

## Run locally

Open `index.html` directly, or run a static server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deploy on Cloudflare Pages from GitHub

1. Create a GitHub repository and push these files.
2. In Cloudflare, go to Workers & Pages > Create application > Pages > Connect to Git.
3. Select the GitHub repo.
4. Build command: leave blank.
5. Build output directory: `/`.
6. Deploy.

For a later React/Vite version, use build command `npm run build` and output directory `dist`.
