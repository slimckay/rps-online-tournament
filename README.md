# RPS Online Tournament

Points-based online Rock Paper Scissors tournament game for 2–4 players.

## Features
- Points only (no money)
- Draws share points (both get +1, winner gets +2)
- Tournament mode:
  - 2 players: direct match
  - 3 players: one bye, then winner plays the waiting player
  - 4 players: random pairing, winners play final
- Online rooms with shareable code
- Works with friends anywhere

## Setup (one-time)
1. Create a free Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable Realtime Database (test mode)
3. Add a web app and copy the config
4. Paste the config into `index.html` (search for `firebaseConfig`)
5. Open `index.html` in a browser

## How to Play
1. Enter your name → Create Room
2. Share the room code with friends
3. Friends join with the code
4. Host starts the tournament when ready

## Tech
- Single HTML file
- Firebase Realtime Database for multiplayer
- No backend needed beyond Firebase

Made for fun with friends.