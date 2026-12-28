# iOS: `appStartPath` is ignored once a server base path is persisted (Capacitor 9)

1. `npm install && npx cap sync ios && npx cap open ios`, then run the app. It shows `/boot/index.html`.
2. Tap **Install update**. This stores a copy of the web app and persists it as the server base path, like live update plugins do.
3. Stop the app and start it again.

Capacitor 9 shows `/index.html`. Capacitor 8 shows `/boot/index.html`.
