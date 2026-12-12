# Swara – Telugu, Tamil, Hindi, Kannada & Pop music

A Spotify-style music website built with plain **HTML, CSS and JavaScript**. There's no build step and no server code.
Songs play through **Spotify's official embedded player**, so the site never hosts or copies any music files.

## Features

- **Home** page with a greeting, quick picks, and rows for Trending, Telugu, Tamil, Hindi, Kannada and Pop
- A **collection page** for each language or genre
- **Search** across the site, with a one-click "Search on Spotify" link
- **Your Library**: paste any Spotify song, album, playlist or artist link to save it, and tap ♥ to like things.
  Saved items are stored in the visitor's browser.
- A **Now playing** player that keeps playing while you browse. It sits on the right on computers and at the bottom on tablets and phones.
- Real titles and cover art loaded from Spotify. Links that no longer exist are hidden automatically.
- Works on phones, with a bottom navigation bar.

> **Full songs vs previews:** visitors who are logged in to Spotify in the same browser hear full songs.
> Everyone else hears 30-second previews. This is Spotify's rule for embedded players.

## Add or change music

Open `js/catalog.js`. Each line is one Spotify link:

```js
{ url: 'https://open.spotify.com/playlist/37i9dQZEVXbLZ52XmnySJg', title: 'Top 50 – India' },
```

To get a link, open a playlist, album or song in Spotify, then choose **Share → Copy link** and paste it as a new line in the right section.
The `title` is only used until Spotify's real title loads. To add a whole new section (for example Malayalam or Punjabi),
copy one `{ id: ..., items: [...] }` block, then change its `id`, `name`, `icon` and `color`.

## Run it on your computer

Open the folder in VS Code, then right-click `index.html` → **Open with Live Server**.
Don't double-click `index.html`, because browsers block the JavaScript when a page is opened as a `file:///` address.

## Deploy on Netlify

1. In Netlify, choose **Add new project → Import an existing project → GitHub**, then pick this repository.
2. Leave the build command empty. The publish directory is `.`, which `netlify.toml` already sets.
3. Click **Deploy**. Every push to `main` updates the site.

You can also drag the folder onto https://app.netlify.com/drop.

## Files

```
index.html       page layout (sidebar, main area, now-playing player)
css/style.css    the dark theme and phone/tablet layouts
js/catalog.js    your playlists by section  <- edit this to change music
js/app.js        pages, search, library and player
favicon.svg      logo
netlify.toml     Netlify settings
```
