EH4 Smart Planner PWA Package

What is inside
- index.html -> the planner app
- manifest.webmanifest -> install metadata
- sw.js -> offline/service-worker support
- icons/ -> app icons for install

Important
A PWA cannot be installed properly from a local file opened as file://.
To install it on Android, serve this folder from an HTTPS web address.

Fast free hosting options
1. GitHub Pages
2. Netlify Drop
3. Cloudflare Pages

Simple path with GitHub Pages
1. Create a GitHub account if needed.
2. Create a new public repository, for example: eh4-smart-planner
3. Upload every file from this folder, keeping the same structure.
4. In the repository settings, open Pages and publish from the main branch.
5. Open the generated HTTPS link in Chrome on Android.
6. Tap the planner's Install app button, or Chrome menu > Install app / Add to Home screen.

If you only want to test locally on a computer
- Run a simple local server, for example:
  python -m http.server 8000
- Then open http://localhost:8000

Note about reminders
The planner's reminders work while the app is open. It is not set up with a server push system, so it will not send true background push notifications after the app is fully closed.
