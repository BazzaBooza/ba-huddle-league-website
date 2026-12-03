# BA Huddle League

A leaderboard for the BA team's fortnightly huddle games (skribbl.io, Gartic Phone, JKLM, GeoGuessr and more). It has a podium, Hall of Fame badges, full standings, player profiles and a results form.

- **Hosting:** GitHub Pages serves `index.html` from the `main` branch.
- **Data:** Firebase Firestore (free Spark plan). Anyone can view the board.
- **Adding results:** Google sign-in. Only the emails listed in the Firestore rules can add or change results.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: layout, styles and logic |
| `firebase-config.js` | The Firebase web settings. These are public by design. |
| `firestore.rules` | Database rules: public reads, editor-only writes |

## Setup

1. **Firebase project.** Go to [console.firebase.google.com](https://console.firebase.google.com) and create a project (Analytics isn't needed).
   - Under **Build → Firestore Database**, create a database in production mode.
   - Under **Build → Authentication → Sign-in method**, enable **Google**.
   - Under **Authentication → Settings → Authorized domains**, add `bazzabooza.github.io`.
   - Under **Project settings → Your apps**, add a **Web app** and copy its `firebaseConfig` into `firebase-config.js`.
2. **Rules.** Copy `firestore.rules` into **Firestore → Rules**. Replace the example email with the editors' real addresses, then click **Publish**.
3. **GitHub Pages.** In the repo, go to **Settings → Pages**, set **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. **Import the old data.** Open the site and sign in with an editor email. While the board is empty, a banner offers **Import file**. Pick the JSON export from the old leaderboard. It's read in your browser and never added to this repo.

## Adding an editor

Add their email to the list in **Firestore → Rules** in the Firebase console and publish. No code change or redeploy is needed.
