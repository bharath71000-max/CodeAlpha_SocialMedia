# SocialSpace – Media Sharing Edition

A runnable Node.js full-stack social media demo with image, video and audio attachments.

## Features
- Register and log in; passwords are salted and hashed with Node.js `scrypt`
- Create text posts or posts containing up to 6 image, audio or video files
- Preview selected file names before publishing
- View uploaded images, play videos and play audio in the feed
- Like posts and add comments
- Persistent JSON data in `data/db.json`; uploaded files in `uploads/`

## Requirements and run
Node.js 18+ is required. No third-party npm packages are needed.

```powershell
npm.cmd install
npm.cmd start
```

Open http://localhost:3001.

If port 3001 is busy:
```powershell
$env:PORT=3004
npm.cmd start
```

## Upload limits and formats
Maximum 6 attachments per post, 25 MB per file. Supported MIME types include JPEG, PNG, GIF, WebP; MP4, WebM, OGG, QuickTime; MP3, WAV, OGG, WebM, AAC and MP4 audio. Actual playback depends on the browser's codec support.

## Important
This is an educational local demo, not a production-ready social network. The JSON store and in-memory sessions are not designed for concurrent production traffic. Before public deployment, add a production database, durable sessions, CSRF protection, rate limiting, moderation, malware scanning, storage quotas and access controls. Back up both `data/` and `uploads/`.
