# Friday prayer poster (ހުކުރު ނަމާދު ޕޯސްޓަރު)

A web app for making the weekly Friday prayer poster. It has a login page, an admin panel and a user panel.

- **Admin panel:** keep the lists of mosques (މިސްކިތް), imams (އިމާމު) and substitute imams (ބަދަލު އިމާމު), the poster's default text, the Facebook page link and the list of admins.
- **User panel:** pick the Friday date and the names, then export a PNG or post it to the Facebook page.

Login and the shared lists use **Firebase**, which is free for this amount of use. Fonts: Faruma and A_Waheed load from [fonts.mv](https://fonts.mv).

## Setup (about 15 minutes, one time)

### 1. Put the files on GitHub
1. On github.com, click **New repository**. Name it `hukuru-poster`, make it **Public**, and click **Create repository**.
2. Click **uploading an existing file** and drag in everything from this folder (`index.html`, `firebase-config.js`, `firestore.rules`, `README.md`, `.nojekyll`, and the `assets` folder). Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Branch*, choose `main` and `/ (root)`, then click **Save**.
4. After a minute your site is at `https://rim1168.github.io/hukuru-poster/`.

### 2. Create the Firebase project
1. Go to [console.firebase.google.com](https://console.firebase.google.com), click **Create a project** and name it (for example `hukuru-poster`). Google Analytics is not needed.
2. **Authentication** → *Get started* → **Email/Password** → turn on → Save.
3. **Authentication → Settings → Authorized domains** → *Add domain* → `rim1168.github.io`.
4. **Firestore Database** → *Create database* → choose a location → start in **production mode**.
5. **Firestore → Rules**: replace everything with the contents of `firestore.rules` and click **Publish**.
6. **Project settings** (gear icon) → *Your apps* → click the **Web** icon `</>` → register the app (any name). Copy the values from the `firebaseConfig` it shows into `firebase-config.js` on GitHub (open the file → pencil icon → paste → Commit).

### 3. Create accounts and the first admin
1. **Authentication → Users → Add user**: add an email and password for yourself, and for each person who will make posters.
2. **Firestore → Start collection**: Collection ID `config`, Document ID `admins`, field `emails` of type **array**, with one item: your email address (lowercase). Save.
3. Open the site, log in, and in the admin panel click **Add the sample names from the template** (or add your own). From then on you can add more admins in the admin panel itself.

## Notes
- The Firebase values in `firebase-config.js` are meant to be public. Your data is protected by the rules: only logged-in accounts can read, and only admins can change anything.
- Users can't sign themselves up. An admin adds accounts in Firebase (Authentication → Users).
- **Forgot password?** on the login page sends a reset email.
- The Hijri date uses the Umm al-Qura calendar. Users can correct it if the local moon sighting differs.
