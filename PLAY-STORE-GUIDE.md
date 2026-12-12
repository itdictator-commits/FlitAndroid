# Publishing Flit on Google Play

Everything Google Play asks for is in this project. Follow the steps in order; the whole first release takes about an hour of your time, plus a 14-day test period if you have a new personal developer account.

| Item Play asks for | Where it is |
|---|---|
| App bundle (`.aab`), signed with your upload key | Built by GitHub Actions (step 2) |
| App icon, 512 × 512 | `store-listing/play-icon-512.png` |
| Feature graphic, 1024 × 500 | `store-listing/feature-graphic-1024x500.png` |
| Phone screenshots, 1080 × 1920 | `store-listing/screenshots/` (6 images) |
| Store listing text | Section 5 below |
| Privacy policy URL | `docs/privacy-policy.html`, published free with GitHub Pages (step 3) |
| Data safety, content rating, ads and audience answers | Section 6 below |

The app targets Android 16 (API level 36), which Google Play requires for new apps from 31 August 2026, and runs on Android 7.0 and newer.

---

## 1. Before you start: two decisions that are hard to change later

- **App ID: `com.flit.arrowescape`.** It becomes permanent the moment you upload the first build. To change it, edit `applicationId` in `app/build.gradle` *before* your first upload.
- **App name: "Flit".** The name on the store can be changed later, but pick your final one now if you can. It is set in `app/src/main/res/values/strings.xml` and in the store listing.

Also fill in the blanks (`[Developer name]`, email, address, city) in `docs/privacy-policy.html` and `docs/terms.html`.

## 2. Build the release on GitHub

1. Create a **private** repository on github.com and upload everything in this folder (including the hidden `.github` folder).
2. Open the private key package (`Flit-upload-key-PRIVATE.zip`, delivered separately — **never** upload it to GitHub). Follow `KEY-DETAILS.txt` inside it to add the four secrets under **Settings → Secrets and variables → Actions**:
   `FLIT_KEYSTORE_BASE64`, `FLIT_KEYSTORE_PASSWORD`, `FLIT_KEY_ALIAS`, `FLIT_KEY_PASSWORD`.
3. Go to **Actions → Build Flit → Run workflow**. After 3–5 minutes, open the finished run and download **Flit-build**. It contains:
   - `Flit-release.aab` — the file you upload to Google Play
   - `Flit-release.apk` — the same release, to install on your own phone
   - `Flit-test.apk` — a test build

If the run shows a red ✗, open it, copy the error lines, and ask for a fix.

## 3. Publish the privacy policy (free, with GitHub Pages)

Play needs a privacy policy at a public web address. Because a private repository can't use free GitHub Pages, use a second, **public** repository just for the policy pages:

1. Create a public repository, for example `flit-legal`, and upload the three files from the `docs` folder (`index.html`, `privacy-policy.html`, `terms.html`) plus `.nojekyll`.
2. In that repository: **Settings → Pages → Source: Deploy from a branch → Branch: main / root → Save**.
3. After a minute your policy is live at
   `https://<your-github-name>.github.io/flit-legal/privacy-policy.html`.
   Open it in a browser to check it loads.

## 4. Create the app in Play Console

1. Sign up at [play.google.com/console](https://play.google.com/console) (one-time US$25 fee, plus identity verification).
2. **Create app** → App name `Flit` → Default language → **Game** → **Free** → accept the declarations.
3. Follow the **Dashboard** checklist. Sections 5 and 6 below give the text and answers for each item.

**New personal developer accounts** (created after 13 November 2023) must run a **closed test with at least 12 testers who stay opted in for 14 days in a row** before production is unlocked:

1. **Testing → Closed testing → Create track** → upload `Flit-release.aab`.
2. Add at least 12 testers' Gmail addresses (ask friends and family; 15 or more gives you a margin if someone drops out).
3. Send them the opt-in link. They must join through the link and install from Play, then keep it installed for 14 days.
4. Don't change the testers or upload many new builds during the 14 days.
5. After 14 days, **Apply for production** and answer the questions about your test.

Organisation accounts skip this test and can go straight to **Production**.

## 5. Store listing text

**App name** (max 30 characters)

```
Flit: Curved Arrow Puzzle
```

**Short description** (max 80 characters)

```
Tap the curved arrows in the right order to free Pip the bird. Calm and clever.
```

**Full description** (max 4000 characters)

```
Pip the little blue bird is trapped in a tangle of curved arrows. Can you set Pip free?

Tap an arrow and it glides out along its curve, but only if nothing stands in front of its head. Tap a blocked arrow and you lose a heart. Find the right order, clear every arrow, and watch Pip fly away.

HOW TO PLAY
• Look where each arrowhead points
• Tap arrows whose path out is clear
• Clear the outer arrows to open the way for the inner ones
• Three hearts per level: plan before you tap

FEATURES
• Hundreds of levels across four tiers: Beginner, Intermediate, Advanced and Expert, from 5 arrows to more than 50
• Every level is checked to be solvable
• A fresh Daily Challenge every day, with streaks
• Hints, undo and earn up to 3 stars per level
• Pip reacts to every move: worried, hopeful, happy, and flying free
• Calm sounds, soft music and gentle vibration (each can be switched off)
• Large touch targets, screen-reader labels and support for bigger text

NO ADS, NO TRACKING, PLAYS OFFLINE
Flit has no ads, no accounts and no tracking, and it doesn't use the internet at all. Your progress is saved on your phone.
```

**Category:** Game → Puzzle. **Tags:** Puzzle, Brain games, Logic, Casual, Offline.
**Contact email:** your email (shown publicly on the store).
**Privacy policy:** the GitHub Pages link from step 3.

**Graphics** (from `store-listing/`): app icon `play-icon-512.png`, feature graphic `feature-graphic-1024x500.png`, and the 6 phone screenshots. Tablet screenshots are optional.

## 6. Answers for Play Console's forms

These answers match what the app actually does. If you add ads, analytics, sign-in or online features later, these answers and the privacy policy must change first.

| Form | Answer |
|---|---|
| **Privacy policy** | Your GitHub Pages link |
| **App access** | All functionality is available without special access |
| **Ads** | No, my app does not contain ads |
| **Content rating** (IARC questionnaire) | Category: Game. Answer **No** to violence, fear, sexuality, language, controlled substances, gambling, user interaction, sharing location and digital purchases. Expected rating: Everyone / 3+ |
| **Target audience** | Simplest review: ages **13 and over**. If you also tick younger ages, Play's Families policy applies; Flit already meets it (no ads, no data collection), but the review takes longer |
| **Data safety** | Does your app collect or share any required user data types? **No**. The app has no internet permission and keeps game progress only on the device |
| **Government app** | No |
| **Financial features** | None |
| **Health** | No health features |
| **News app** | No |

## 7. Releasing updates

1. Change the game, then raise `versionCode` by 1 (and update `versionName`) in `app/build.gradle`.
2. Push to GitHub; the workflow builds a new `Flit-release.aab`.
3. In Play Console, create a new release on your track and upload it. Every upload must have a higher `versionCode` than the last one.

**Keep `Flit-upload-key-PRIVATE.zip` safe.** Every update must be signed with the same upload key. If it is lost, Play Console lets you request an upload key reset, which takes a few days.
