# PhyZone

A/L past, provincial and Ministry of Education papers for Maths and Bio students.

## Setup
1. Create a Firebase project and add a Web app. Paste its config into `firebaseConfig` in `index.html`.
2. Authentication: enable Email/Password and add your admin user.
3. Put that user's UID into `ADMIN_UID` in `index.html` and into `firestore.rules`.
4. Create a Firestore database and publish the contents of `firestore.rules` under its Rules tab.

## Hosting on GitHub Pages
Repository Settings > Pages > Deploy from a branch > `main` / `(root)`.

Admin panel: add `#admin` to the end of the site address.

Never put your admin password in any file in this repository.
