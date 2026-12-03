# Interval Timer

Interval timer web app for iPhone. Beeps play over your music (Spotify / YouTube keep playing), and the clock can float as Picture-in-Picture while you use other apps.

## Use

Open in **Safari** → pick a preset → tap the **Picture in Picture** button (top right) → switch to your music app.

## Notes (tested on iPhone)

- Floating works in Safari tabs only. Home Screen web apps (standalone) can't do Picture-in-Picture (WebKit bug 303885), so `manifest.webmanifest` uses `"display": "browser"` to make the Home Screen icon open in Safari.
- Beeps use `navigator.audioSession.type = "ambient"`, so they mix with music. They are silent when the iPhone is in silent mode.
- If another app pauses the floating video, the page plays it again.
- Stops when the screen is locked.
