# Points Claim System — Frontend

React/Vite UI for the points claim system, with user selection, leaderboard and history sections and an API service layer.

## Project structure

- `index.html` — Page entry point
- `src/` — Application source

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/Ranking-based-frontend.git
cd Ranking-based-frontend
```
### Application


```bash
npm install
npm run dev
```
Available checks: `npm run build`, `npm run lint`, `npm run preview`.

Configure the API base URL in the existing client API service before testing against a locally running backend. Do not include secrets in browser code.

## Technology

`react` · `vite` · `tailwindcss`

## Verification

Pair with [Ranking-based-backend](https://github.com/sumitkshatrya/Ranking-based-backend); select a test user, claim points and verify the leaderboard and history refresh.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
