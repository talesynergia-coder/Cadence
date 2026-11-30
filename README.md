# Cadence — study companion

A standalone study app. Paper-and-ink look that re-colours itself to the song you're playing.

## Features
- Focus: exam countdown, stopwatch + Pomodoro (25/5, 50/10, 90/15) that auto-logs focus blocks, subject tagging,
  daily goal ring + streak, today's plan, spaced-revision queue, generated soundscapes
- Music: link Spotify, browse playlists / liked / recent / search, play, queue, mini player on every screen
- App colour: Match song (album-art colours), Custom (any colour), or Classic — Settings → App colour
- Plan: paste your syllabus, set hours per day / plan length in days / study days per week / session length, and Cadence builds a day-by-day planner whose blocks land in Today’s plan as tickable tasks —
  exam-weighted chapter allocation, interleaved subjects, built-in spaced revision (1, 3, 7, 21, 45 days), slack and rest days.
  One tap pushes the next 7 days into Today's plan and adds the chapters to Syllabus
- Syllabus photos & test notices: pick a photo or screenshot of a syllabus, test notice or table and Cadence reads it on-device (Tesseract.js, fetched once). It finds the subjects, splits their chapter lists (commas, "+", semicolons), skips logos, session/phase lines, dates and timings, normalises lines like "Class 12th Full Syllabus", and shows a review card before anything is added — with a test date you can set as the exam date in one tap. If a subject label can't be read, its chapters are filed under the missing subject and clearly flagged, with a one-tap subject picker
- Saves everything: syllabus text, hours/study-day settings, chapters, sessions, tasks, plan and missed-day reasons are stored on the device and included in backups
- Syllabus: chapters by subject, "topic left", confidence, auto revision (1, 3, 7, 21, 45 days)
- Calendar: heat-map month, per-day entries, last-7-days chart, time by subject
- Missed days: log why you couldn't study (one-tap reasons + a note), shown on Focus when today has no time yet and kept with the day in Calendar
- Mocks: Physics / Chemistry / Biology marks out of 720, trend chart, weakest-subject callout
- Glance: full-screen desk board (timer, countdown, today, syllabus)

## Spotify setup (one time)
1. developer.spotify.com/dashboard → your app (Client ID 599e9eb44fcf4a729e8ad3d5afdd7f10) → Settings → Redirect URIs
2. Add your hosted Cadence URL exactly as shown in Cadence → Music → "Connect Spotify" (e.g. https://yourname.github.io/cadence/)
3. If the app is in development mode, add your Spotify account under User management
4. Open Cadence → Music → Connect Spotify. Spotify Premium is needed to play.
Cadence plays music inside the browser first (Spotify Web Playback SDK, Premium). The Music screen shows whether the browser player is ready, or why it can’t start. If the browser blocks it (Spotify doesn’t officially support iPad browsers), Cadence falls back to controlling the Spotify app.

## Host (GitHub Pages)
Upload everything in this folder to a repo root (keep icons/) and enable Pages.
The home-screen icon is embedded inside index.html, so it works even if icons/ is missing.
iPad: Safari → Share → Add to Home Screen (delete any old Cadence icon first).

## Files
index.html, manifest.webmanifest, sw.js (offline), icons/

## Credits
Built with a lot of love — and a very special thank-you to my bestie **Varnika**, for the endless encouragement, the honest feedback and for putting up with me while this came together, and for also giving me this idea, inspiring me with her version of the app first. This one's for you. 💛
