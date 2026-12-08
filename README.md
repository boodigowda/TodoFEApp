# Daymark React frontend

This React app uses the FastAPI service in the separate `TodoApp` repository.

## Start the API

From the backend `TodoApp` folder, activate your Python environment and run:

```bash
uvicorn main:app --reload
```

The API should be available at `http://localhost:8000` for local development. Set `VITE_API_URL` to the deployed FastAPI service URL when building the frontend for Render.

## Start the React app

From the `TodoFEApp` folder, install dependencies and start Vite:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). The UI supports registration, sign-in, listing and filtering the signed-in user's todos, viewing a todo by selecting it, creating, editing, completing, and deleting todos. Set `VITE_API_URL` in a local `.env` file if the API uses a different URL.

## Render deployment

Deploy this repository as a Render Static Site with build command `npm install && npm run build` and publish directory `dist`. The frontend defaults to the deployed API at `https://coding-with-roby-deployment.onrender.com`. You can set `VITE_API_URL` on the Static Site to override that value. Vite embeds it during the build, so redeploy after changing it.

The FastAPI backend must allow `https://todofeapp.onrender.com` in `CORS_ORIGINS`. If unset, the backend code allows this deployed frontend and the local Vite origins. If you set `CORS_ORIGINS` in Render, include the full frontend origin there; for multiple origins, separate them with commas.
