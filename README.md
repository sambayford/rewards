# Reward$

A simple chore tracker for kids. Tap **+** when a kid does a chore, tap **−** to
undo, and **cash out** their tally into pocket money. Multiple kids, multiple
parents, multiple devices — everyone sees the same data.

**Live app:** https://sambayford.github.io/rewards/

## Features

- Add as many kids as you like, each with a name, emoji and their own $ rate per chore
- Plus / minus buttons to record chores, with the amount owed shown per kid and in total
- Cash out a kid's tally in one tap; cash-outs are kept in a History tab
- Syncs live across devices (both parents see updates within about a second)
- Export / import a JSON backup from Settings
- Single self-contained `index.html` — no build step, no dependencies to install

## How it works

The whole app is one `index.html` (HTML, CSS and JavaScript) hosted on GitHub
Pages. The Firebase SDK is loaded from Google's CDN.

### Where the data is stored

All chore data lives in **Firebase Firestore**, not on the device:

- One document: `families/shared`
- Shape: `{ kids: [ { id, name, icon, rate, tally, history: [ { id, date, points, amount } ] } ] }`
- The amount owed is always calculated (`tally × rate`), never stored
- A live listener keeps every signed-in device in sync; changes are saved to
  Firestore after a short (350 ms) debounce so rapid taps batch into one write
- Saves are last-write-wins on the whole document, and there is no offline mode —
  changes need a connection to save

Nothing else is kept on the device (the only `localStorage` use is a temporary
key that remembers your email while you complete an email sign-in link).

### Sign-in and access control

Supported sign-in methods: email + password, passwordless email link, and Google.
There is no sign-up screen in the app — you create email/password users yourself
in the Firebase console.

**The Firestore security rules are what protect your data**, not the sign-in
methods. Email link and Google automatically create an account for anyone who
completes the flow, so the rules must only allow your approved email address(es)
— never just "any signed-in user".

The Firebase config values in `index.html` are not secrets (every Firebase web
app exposes them); access is controlled by the rules and Firebase's authorized
domains.

## Run your own copy

Everyone uses their own Firebase project, so your family's data is completely
separate from anyone else's.

1. **Fork** this repo and enable **GitHub Pages** (Settings → Pages → deploy from
   the `main` branch, root folder).
2. Create a free project at the [Firebase console](https://console.firebase.google.com).
3. **Authentication → Sign-in method:** enable *Email/Password* (and optionally the
   *Email link* toggle and/or *Google*).
4. **Authentication → Settings → Authorized domains:** add your GitHub Pages domain
   (e.g. `your-username.github.io`).
5. **Firestore Database:** create a database, then publish rules that restrict access
   to your approved email(s):

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if request.auth != null
           && request.auth.token.email in ['you@example.com', 'partner@example.com'];
       }
     }
   }
   ```

6. **Project settings → General → Your apps:** add a Web app and copy its config.
7. In `index.html`, replace the values in the `FIREBASE_CONFIG` constant with yours.
8. Create your users: **Authentication → Users → Add user** (or just use Google /
   email link with an address that's in your rules).

If the app says *"Firestore denied access"*, the email you signed in with isn't in
your rules (or the rules haven't been published).

## Updating

The app checks for a newer `APP_VERSION` each time it loads and offers to reload
when one is available. If you change behaviour, bump `APP_VERSION` and add an entry
to the in-app "What's new" list.

## Licence

MIT — see [LICENSE](LICENSE).
