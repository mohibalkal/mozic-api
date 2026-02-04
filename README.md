# Mozic API

FastAPI backend for Mozic music streaming application with Tidal integration.

## Features
- 🎵 Tidal music search and streaming
- 🔍 Search tracks, albums, artists, and playlists
- 🎧 High-quality audio streaming
- 🔄 Multiple quality options (LOSSLESS, HIGH, LOW, HI_RES)

## Deployment

### Render
This API is deployed on Render. Click the button below to deploy your own instance:

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

### Environment Variables
No environment variables required for basic functionality.

## API Endpoints

- `GET /search/?s={query}` - Search tracks
- `GET /search/?al={query}` - Search albums
- `GET /search/?a={query}` - Search artists
- `GET /search/?p={query}` - Search playlists
- `GET /track/?id={trackId}&quality={quality}` - Get track stream URL

## Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the server
python main.py
```

Server will be available at `http://localhost:8000`

## License
See LICENSE file for details.
