# L'ELITE — Fine Dining Restaurant Web App

A multi-page Levantine fine dining restaurant website built with vanilla **HTML**, **CSS**, **JavaScript**, and **Firebase** (Authentication, Firestore, and Hosting).

---

## Pages

The root `index.html` redirects visitors to the home page (`src/pages/home/home.html`).

| Page | Path | Description |
| --- | --- | --- |
| **Home** | `src/pages/home/home.html` | Landing page with hero media and restaurant overview |
| **Menu** | `src/pages/menu/menu.html` | Featured dishes and menu sections |
| **Booking** | `src/pages/booking/booking.html` | Table reservation page |
| **Orders** | `src/pages/orders/orders.html` | Order categories (meat, chicken, desserts, drinks) |
| **Reviews** | `src/pages/reviews/reviews.html` | Guest testimonials and reviews |
| **Team** | `src/pages/team/team.html` | Chefs and staff showcase |
| **Contact** | `src/pages/contact/contact.html` | Location and contact information |
| **Login** | `src/pages/login/login.html` | Firebase Authentication sign-in / sign-up |

---

## Project Structure

```text
IT/
├── index.html                   # Entry redirect to src/pages/home/home.html
├── firebase.json                # Firebase Hosting configuration
└── src/
    ├── assets/
    │   ├── images/              # Backgrounds, logo, dish and order photos
    │   └── video/               # Promotional ambient videos
    ├── core/
    │   ├── scripts/
    │   │   ├── firebase-config.js  # Firebase SDK v12 initialization (Auth & Firestore)
    │   │   ├── auth-state.js       # Shared auth state handler
    │   │   └── theme.js            # Theme toggle/persistence script
    │   └── styles/
    │       ├── design-tokens.css   # Color, typography, and spacing variables
    │       └── shared.css          # Shared layout and component styles
    └── pages/                   # Feature-organized HTML/CSS/JS pages
```

---

## Local Development

Serve the project root with any static HTTP server (required for ES modules):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## Firebase Hosting Deployment

`firebase.json` is configured to serve the repository root (`.`) while ignoring `firebase.json`, dotfiles, `node_modules/`, and `README.md`.

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

> **Security Note:** Web Firebase config values in `src/core/scripts/firebase-config.js` identify the Firebase project (`app-a2a4c555`). Always protect backend data using strict **Firestore Security Rules** and Firebase Authentication domain restrictions.
