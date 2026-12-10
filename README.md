# SonicFlow

![SonicFlow — Find your next favorite track.](docs/aurora-banner.svg)

[Digital Works](https://tra1er.github.io/digital-work-portfolio/) · [Issues](https://github.com/Tra1er/SonicFlow/issues)

An independent music discovery application that connects to Spotify, explores listening tastes and finds tracks related to your favorites.

## Explore

- Track discovery and similar-song results
- Playlist browsing, listening history and taste profile
- Track DNA, mood exploration and a discovery queue
- Audio previews where available

## Run locally

Requires Node.js and access to the relevant music APIs.

```sh
npm install
npm run dev
```

Use the Vite URL printed in your terminal. The development command launches the frontend and Express server together. Start with `.env.example` and configure `VITE_SPOTIFY_CLIENT_ID`; register the applicable Spotify redirect URI and review server-side API configuration. Never put secrets into Vite client variables or commit them to Git.

```sh
npm run build
npm run preview
```

The preview command serves the frontend build; it does not replace the required API server. Spotify permissions, API restrictions and availability of previews affect functionality. This is an independent project, not affiliated with Spotify. Hosted deployment and full integration tests have not been verified here.
