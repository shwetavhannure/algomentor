# AlgoMentor

**Practice data structures and algorithms with an AI mentor that helps you think before it shows the solution.** AlgoMentor combines a curated problem library, a Monaco code editor, progressive hints, and personal progress tracking in one responsive workspace.

<p align="center">
  <a href="https://algomentor-topaz.vercel.app/"><strong>Open the live app →</strong></a>
</p>

## Highlights

- **Progressive guidance:** Unlock one hint at a time: nudge, approach, pseudocode, then (with confirmation) a full solution. Hints use your problem, selected language, and current code as context.
- **AI code feedback:** Request an estimate of time and space complexity with a short explanation.
- **Focused coding workspace:** Write in the Monaco editor with JavaScript, Python, Java, C++, C, or Go. Adjust editor appearance and use light or dark mode.
- **Curated DSA practice:** Browse problems across topics and difficulty levels, or write your own problem statement.
- **Guest preview:** Try hints and complexity analysis without an account. Guest requests are rate limited; sign in to unlock all hint levels and save progress.
- **Progress dashboard:** Track solved problems, a daily streak, topic activity, and your independence score. The score is the share of solved problems completed using hint level 2 or lower.
- **Account options:** Sign in with email and password or Google, then save your preferred language and editor settings.
- **Choose an AI model:** Use a configured Groq, OpenAI, or Anthropic model. The app uses the selected model for a request; it does not automatically fall back to another provider.

## How it works

```mermaid
flowchart LR
    Browser[React + Vite app] -->|REST API| API[Express backend]
    API --> DB[(MongoDB)]
    API --> AI[Configured AI provider]
    Browser --> Editor[Monaco editor]
```

The frontend is deployed on Vercel. The backend is a separate Express service and needs a reachable MongoDB database and at least one configured AI provider for AI features.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router |
| Code editor | Monaco Editor |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| AI providers | Groq, OpenAI, Anthropic (configured by API key) |
| Authentication | JWT and Google OAuth |

## Run locally

### Requirements

- Node.js and npm
- MongoDB, either local or MongoDB Atlas
- An API key for at least one supported AI provider to use AI features
- A Google OAuth client ID if you want Google sign-in

### 1. Configure the backend

Create `backend/.env`:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/algomentor
JWT_SECRET=replace_with_a_long_random_secret
GROQ_API_KEY=your_groq_api_key
GOOGLE_CLIENT_ID=your_google_oauth_client_id
CLIENT_URL=http://localhost:5173
```

Use the key for the provider you plan to use: `GROQ_API_KEY`, `OPENAI_API_KEY`, or `ANTHROPIC_API_KEY`. To add selectable models, set `EXTRA_MODELS` as a comma-separated list such as `openai:model-id,anthropic:model-id`. `DEFAULT_MODEL` (or `GROQ_MODEL`) can select the default from the configured catalog. Google sign-in is optional; omit the Google keys if you do not need it.

Install and start the backend from the repository root:

```bash
cd backend
npm install
npm run dev
```

The API listens on `http://localhost:5000`. Its health endpoint is `http://localhost:5000/api/health`.

### 2. Configure the frontend

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

`VITE_GOOGLE_CLIENT_ID` is optional when Google sign-in is not used. Then, from the repository root, start the frontend in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). For Google sign-in, use the matching OAuth client ID in both environment files and allow the frontend origin in your Google OAuth configuration.

Keep `.env` files and secrets out of source control. In production, configure the same backend variables in your hosting provider, set `CLIENT_URL` to the deployed frontend origin, and set `VITE_API_URL` to the deployed API URL before building the frontend.

## Project layout

```text
AlgoMentor/
├── backend/
│   ├── config/          # MongoDB connection
│   ├── controllers/     # Auth, problems, AI, models, and stats
│   ├── middleware/      # Authentication, validation, and errors
│   ├── models/          # User, problem, and hint schemas
│   ├── routes/          # REST API routes
│   ├── utils/           # AI providers, Google auth, and stats helpers
│   └── server.js
└── frontend/
    ├── src/
    │   ├── components/  # Editor, hint ladder, navigation, and UI
    │   ├── context/     # Auth, theme, and AI model state
    │   ├── data/        # Curated practice problem library
    │   ├── pages/       # Landing, practice, dashboard, and profile
    │   └── api/         # Backend API client
    └── vercel.json      # Client-side route rewrite
```

## Scripts

| Location | Command | Purpose |
| --- | --- | --- |
| `backend` | `npm run dev` | Start the API with Nodemon |
| `backend` | `npm start` | Start the API |
| `frontend` | `npm run dev` | Start the Vite development server |
| `frontend` | `npm run build` | Build the production frontend |
| `frontend` | `npm run lint` | Run Oxlint |
| `frontend` | `npm run preview` | Preview the production build locally |

## Live demo

[algomentor-topaz.vercel.app](https://algomentor-topaz.vercel.app/)
