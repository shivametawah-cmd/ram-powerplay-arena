# Ram Powerplay Arena – Gym Web App

Roles: **admin** (owner), **trainer**, **member**. Data is stored in Firebase (Auth + Firestore), so everyone sees the same data from any phone.

## Files
- `index.html` – the whole app (kept in the repo root so GitHub Pages also works)
- `firestore.rules` – who can read/write what
- `firebase.json` – hosting + rules config

## Setup (one time)
1. Firebase Console → create project → **Build → Authentication → Sign-in method → Email/Password → Enable**.
2. **Build → Firestore Database → Create database** (production mode).
3. **Project settings → Your apps → Web (`</>`)** → copy the config → paste into `cfg` in `index.html`.
4. **Create the first admin** (only manual step):
   - Authentication → Users → **Add user** (your email + password) → copy the **User UID**.
   - Firestore → **Start collection** `users` → Document ID = that UID → fields:
     `role` = `admin`, `name` = `Owner`, `phone` = `98xxxxxxxx`, `email` = your email
5. Deploy:
   ```
   npm i -g firebase-tools
   firebase login
   firebase use --add        # choose your project
   firebase deploy           # deploys hosting + firestore rules
   ```
6. GitHub (repo root = these files; optional free hosting: repo Settings → Pages → Deploy from branch `main` / root. Then add your github.io domain in Firebase Authentication → Settings → Authorized domains): `git init && git add . && git commit -m "gym app"` → push to a new repo.
   (The Firebase web config is not secret; the security comes from `firestore.rules`.)

## Daily use
1. Login as admin → **Plans** → add membership plans.
2. **Members** → admit member (creates their login) → if they pay now, the receipt opens.
3. **Trainers** → create trainer logins.
4. Trainer/member logins work on the same page.

## Phase 2 additions
- Admin → **Reports**: 12-month fees/expense/profit table, category-wise expenses, CSV download (members, payments, expenses).
- Admin → **Settings**: gym address and phone, printed on every receipt.
- Member → **Fees**: own payment history and receipts.
- Admin → Members → **Remove**: disables a member's login (old payments stay).
- Trainer view shows weight change since first measurement.
- After updating, run `firebase deploy` again (rules changed).

## Landing page (v3)
- Public landing page with the three plans (Iron Core, Turbo Track, Smash Zone); login opens from it.
- Gym address/phone (Admin → Settings) show on it, so `settings` is now publicly readable in `firestore.rules` → **publish the rules again**.

## Notes
- Allow pop-ups in the browser so the receipt window can open (receipts can be reopened from Fees → Payments).
- Deleting a member's *login* is done in Firebase Console → Authentication (the app only creates logins).
