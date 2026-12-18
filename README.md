# Project Violet

Project Violet is a billboard booking and field-agent coordination app.

| Directory | Contents |
| --- | --- |
| [frontend](frontend/) | React and Vite web app, dashboards, API client and styles |
| [backend](backend/) | Express API, MongoDB models, authentication, booking and job services |

## Run locally

Install Node.js and npm and start MongoDB. In the backend directory, copy `.env.example` to `.env`. Set `MONGODB_URI` to your database and set `JWT_SECRET` to a unique value. You can generate one with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.

Start the API from the repository root:

```sh
cd backend
npm ci
npm run dev
```

In a second terminal, start the web app from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

Open http://localhost:3000. Vite forwards API and upload requests to port 5000. The API health endpoint is http://localhost:5000/health.

## Production build

Run `npm run build` in `frontend/` to create `dist/`. For a separately hosted API, set `VITE_API_URL` to its origin before building. For a same-origin deployment, forward `/api` and `/uploads` to Express.
# Demo video link - https://drive.google.com/file/d/1AD2rTFRfWg7CCdFB8pYo2usIK8rpqFRP/view?usp=sharing
See the [API documentation](backend/API_DOCUMENTATION.md) for endpoint details.
