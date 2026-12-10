# Keep Walking Shoes Shop: setup

Files: index.html, firebase-config.js, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

## 1. Firebase (10 minutes)
1. console.firebase.google.com > Add project > name it "keep-walking-shoes".
2. Build > Authentication > Get started > turn on **Email/Password**. Under Users, click **Add user** and create one login for the owner and one for you. Do not add a sign-up page.
3. Build > Firestore Database > Create database > production mode > pick the nearest region.
4. Firestore > Rules, paste the rules below (put in your two real emails) and Publish.
5. Project settings (gear) > Your apps > Web (</>) > register app > copy the config into `firebase-config.js`.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null
        && request.auth.token.email in ["owner@example.com", "you@example.com"];
    }
  }
}
```

## 2. GitHub Pages
1. Create a GitHub repository, upload all six files to the root.
2. Settings > Pages > Source: Deploy from branch > main > / (root) > Save.
3. Your link will be https://YOURNAME.github.io/REPO/
4. Firebase > Authentication > Settings > Authorized domains > add `YOURNAME.github.io`.

## 3. Install on the Android phone
Open the link in Chrome, sign in, tap the menu (three dots) > **Install app** (or Add to Home screen). It installs as **Keep Walking Shoes Shop** with its own icon and opens full screen.

## Notes
- Sales saved without internet sync automatically when the phone is back online.
- Profit = shoes sold − their buying cost − expenses. Money received from old debts shows under Cash received.
- To change the name or colours later: manifest.webmanifest and the :root colours in index.html. After updating files, change `kws-v1` in sw.js to `kws-v2` so phones pick up the new version.
