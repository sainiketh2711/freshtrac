# FreshTrack
A polished local-first inventory and essentials tracker.

## Run
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Open `index.html` with a local static server (recommended: VS Code Live Server), or run `python -m http.server 5500` in the folder and visit http://localhost:5500.
4. Register using any valid email format and a password of at least 6 characters.

## Features
- Registration and login without email verification
- Add, edit, delete and search inventory items
- Categories, quantity, unit, unit price, location and expiry dates
- Expiry status alerts, inventory value and category insights
- Activity history and CSV export
- Responsive dashboard and local data persistence

## Storage and security
This is a local browser demo. Accounts and data are stored in localStorage and do not sync across devices. Passwords are SHA-256 hashed in-browser, but this is not production-grade authentication. Do not use a reused or sensitive password. For multi-device/public deployment, add a real backend and secure authentication.
