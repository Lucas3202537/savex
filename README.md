# SaveX

A single-page, serverless web tool that saves videos from public X (Twitter) posts in their original quality. Works for overseas visitors out of the box; there is no build step, no tracking and no account.

## Features

- Paste one post link, or up to 20 links separated by new lines or spaces.
- Lists every MP4 quality X publishes for the post (resolution + approximate size).
- Direct download with progress; if X's video CDN is unreachable or the browser blocks the save, SaveX automatically switches to a backup relay (via x-downloader.com) and keeps going.
- Batch mode: per-item status, per-item quality, download one or **Download all**, stop at any time.
- English first, one-click 中文 switch. Works on desktop and mobile.

## How it works

1. Post metadata (author, text, media list) is read from the public `api.fxtwitter.com` endpoint, with `api.vxtwitter.com` as fallback.
2. The video file is fetched straight from X's CDN (`video.twimg.com`) in the browser and saved as `SaveX_<author>_<post id>_<quality>.mp4`.
3. If step 2 fails (network blocked / CORS / webview), the page asks the backup relay for a mirror of the same post and downloads from there. If even that is blocked, it shows per-quality backup links you can open manually.

## Deploy

It is one file. Publish `index.html` with GitHub Pages, Netlify, Vercel, Cloudflare Pages or any static host.

## Disclaimer

SaveX is an independent tool and is not affiliated with X Corp. Only download videos you own or have permission to save, and respect the creator's rights and X's Terms of Service.
