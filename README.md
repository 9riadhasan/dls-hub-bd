# DLS Hub BD

Dream League Soccer community website for Bangladesh — tournaments, team rankings, champion hall, player guides, and Season Pass shop.

## Features

- 8 / 16 / 32-team tournaments with groups, fixtures, auto points tables, knockout brackets, and top scorer rankings
- Permanent FIFA-style Top 100 team ranking with history
- World Cup qualification (every 3 months)
- Champion Hall
- Legendary & Special players, stats & max upgrade guide, positions & gameplay tips
- Season Pass shop with WhatsApp ordering and Facebook contact
- Admin panel (visitors are read-only)

## Firebase setup

The site runs in local mode until a Firebase project is connected. Open the Admin Panel → Firebase Setup inside the site for step-by-step instructions, including the Firestore security rules. Once the `firebaseConfig` is entered, tournament data, rankings, champion history, and shop products are stored in Firestore and visible to all visitors.

## Deploy

This is a single static `index.html`. Deploy it on Netlify (drag-and-drop or connect this repository), or enable GitHub Pages for this repository.
