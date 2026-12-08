# Daymark React frontend

This React app uses the FastAPI service in `../`.

## Start the API

From `fastapi/TodoApp`, activate your Python environment and run:

```bash
uvicorn main:app --reload
```

The API should be available at `http://localhost:8000` for local development. Set `VITE_API_URL` to the deployed FastAPI service URL when building the frontend for Render.

## Start the React app

From `fastapi/frontend`, install dependencies and start Vite:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). The UI supports registration, sign-in, listing and filtering the signed-in user's todos, viewing a todo by selecting it, creating, editing, completing, and deleting todos. Set `VITE_API_URL` in a local `.env` file if the API uses a different URL.

## Render deployment

Deploy `fastapi/frontend` as a Render Static Site with build command `npm install && npm run build` and publish directory `dist`. Add `VITE_API_URL` to the Static Site's environment variables with the public URL of the FastAPI Render Web Service (for example, `https://your-api.onrender.com`), then deploy. Vite embeds this value during the build.

On the FastAPI Render Web Service, set `CORS_ORIGINS` to the frontend's public Render URL (for example, `https://your-frontend.onrender.com`). For multiple frontends, separate the full origins with commas. The backend also allows the local Vite origins by default when `CORS_ORIGINS` is unset.
