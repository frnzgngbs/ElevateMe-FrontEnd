# ElevateMe · Front end

The React app for **ElevateMe**, a design-thinking platform that turns a team's rough idea into a well-defined problem, ready to pitch.

Backend: [frnzgngbs/ElevateMe-Backend](https://github.com/frnzgngbs/ElevateMe-Backend). Run it alongside this app.

## The guided flow

```mermaid
flowchart LR
    A[Venn diagram] --> B[Ranking] --> C[Five Whys] --> D[How Might We] --> E[Elevator pitch] --> F[Report]
```

Teams map two or three areas of interest in a Venn diagram, and AI drafts problem statements where they overlap. They rank the statements, dig into the strongest with Five Whys, find the root cause, reframe it as How Might We questions and end with an elevator pitch. Every step builds on the one before it, and the whole session can be reviewed as a report.

## Screens

| Route | Screen |
| --- | --- |
| `/login`, `/register` | Sign in and sign up |
| `/home` | Starting point after sign-in |
| `/venn` | Two- or three-scope Venn diagram that generates problem statements |
| `/rank` | Rank the generated problem statements |
| `/five_whys` | Five Whys for the chosen statement, with regeneration and the likely root cause |
| `/hmw` | How Might We questions for the root cause |
| `/elevator` | The structured elevator pitch |
| `/report` | A report of the whole session |
| `/saved` | Saved problem statements |
| `/room`, `/room/channel/` | Team rooms and their channels, with PDF submissions, comments and scores |

Every screen except sign-in and sign-up is behind a protected route. The auth token is kept in `localStorage`, and a shared Axios instance sends it as `Authorization: Token <token>`.

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18, Material UI 5, lucide-react |
| Routing | React Router 6, with protected routes |
| HTTP | Axios |
| PDFs | react-pdf, for viewing submitted work |
| Tooling | Create React App (react-scripts 5) |

## Run it locally

You need Node.js 18 or later, and the [backend](https://github.com/frnzgngbs/ElevateMe-Backend) running on port 8000.

```bash
git clone https://github.com/frnzgngbs/ElevateMe-FrontEnd.git
cd ElevateMe-FrontEnd
npm install
```

Point the app at your local backend in `src/helpers/constant.js`:

```js
export const API_BASE_URL_DEV = 'http://localhost:8000';
```

Then start it and open http://localhost:3000:

```bash
npm start
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Runs the dev server on port 3000 |
| `npm run build` | Builds the production bundle into `build/` |
| `npm test` | Runs the tests in watch mode |

## Project structure

```
src/
├── pages/        one file per screen (Venn, Ranking, FiveWhys, HMW, Report, Saved, Roompage...)
├── components/   shared UI, app bar, cards and popups
├── hooks/        useAuth
├── helpers/      Axios instance and API base URLs
└── App.jsx       routes
```
