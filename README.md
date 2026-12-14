# PinSpace

A BBM x 2go x MySpace social app: PIN contacts and pings, chat rooms, group chats and profiles with a Top 8.

## Setup
1. Create a Firebase project, turn on Google sign-in (Authentication) and create a Firestore database.
2. Paste `firestore.rules` into Firestore → Rules and publish.
3. Add a Web app in Project settings and paste its config into `firebaseConfig` in `index.html` (search for `PASTE`).
4. Turn on GitHub Pages (Settings → Pages → main, /root) and add your Pages domain to Firebase Authentication → Authorized domains.
