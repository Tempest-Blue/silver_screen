# Silver Screen

Movie browser built with React and Vite.

## Development

Install dependencies and start the local development server:

```sh
npm install
npm start
```

Vite serves the app at `http://localhost:5173`.

The app reads `VITE_SECRET_ACCESS_KEY` and `VITE_ACCESS_KEY_ID` from the environment to access its DynamoDB API key table. Define them in a local `.env` file for development and in the build environment for deployment.

## Production build and deployment

```sh
npm run build
npm run deploy
```

The production bundle is written to `dist/`. Deployment publishes it to the `production` branch for GitHub Pages.
