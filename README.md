# tubePlayer

Live at [https://tubeplay.rolando.ninja](https://tubeplay.rolando.ninja)

A distraction-free YouTube player. Paste a video link or search, and watch in a clean, chrome-free page with no feed, no recommendations and no comments getting in the way.

![tubePlayer on desktop](https://raw.githubusercontent.com/JacksonRolando/tubePlayer/master/public/screenshots/screenshot_wide.png)

## Features

- **Paste a link or search** from one box — full URLs, `youtu.be` links, embeds and bare video IDs all work.
- **Clean player** — a single embedded YouTube player, no sidebar or recommended videos.
- **Lightweight results list** with thumbnails, titles and channel names; pick one and it starts playing.
- **Installable PWA** — add it to your home screen or desktop for a standalone window.
- **Responsive** — works on phones and desktops, with a slide-in settings menu.
- **Local-only API key** — your Google API key never leaves your browser.

## How it works

tubePlayer is a small React app (Create React App + Tailwind CSS). It talks directly to the YouTube Data API v3 from the browser:

- **Pasting a link or ID** doesn't need an API key for playback — the video ID is extracted from the URL and loaded into the embedded player.
- **Keyword search** uses your own YouTube Data API key to query `search` and `videos` endpoints for results and their details.

Without a key, the app still plays pasted links and shows a couple of placeholder results.

## Getting started

You'll need [Node.js](https://nodejs.org/) 16 or newer.

```bash
git clone https://github.com/JacksonRolando/tubePlayer.git
cd tubePlayer
npm install
npm start
```

The app opens at [http://localhost:3000](http://localhost:3000).

### Adding a YouTube API key

Search needs a [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) key:

1. Create a project in the Google Cloud Console and enable **YouTube Data API v3**.
2. Create an API key under **Credentials**.
3. Open the menu (top-left icon) in tubePlayer, paste the key and click **Add Key**.

The key is stored in your browser's `localStorage` and is sent only to Google's API.

## Scripts

| Command         | Description                             |
| --------------- | --------------------------------------- |
| `npm start`     | Run the dev server at `localhost:3000`  |
| `npm run build` | Build a production bundle into `build/` |
| `npm test`      | Run the test runner                     |

## Project structure

```
public/            Static assets, manifest, screenshots
src/
  App.jsx          Main page: player, search box, results, menu
  SearchBox.jsx    Search / link input
  SearchResults.jsx Result list with thumbnails
  Menu.jsx         Slide-in settings panel (API key)
  utils.js         URL parsing, search and playlist loading logic
  ytData.js        YouTube Data API calls
  cryptoness.js    Optional AES-GCM helper for a passphrase-protected key
build/             Committed production build
```

## Notes

- This is an unofficial project and is not affiliated with YouTube or Google.
- Respect YouTube's Terms of Service when using the API.
