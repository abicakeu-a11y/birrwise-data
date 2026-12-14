# birrwise-data

Public word list for the BirrWise app. Every BirrWise phone downloads `words.json` from here (at most once a day, only when online) and uses it to understand reasons like "coca cola", "omo" or "habesha beer".

Nothing is uploaded here by the app; it only reads this file.

## Adding words
1. Open `words.json` on GitHub → click the pencil (Edit).
2. Add a word inside the right category's list, in quotes, with a comma, e.g. `"sprite",`
3. Click **Commit changes**. Phones pick it up within a day.

Categories: food, groceries, transport, housing, communication, health, shopping, entertainment, education, family, gifts, savings, fees, misc, ownTransfer.
`merchants` are shop/station names that appear in bank messages (who you paid).

Keep the file valid: words in "quotes", separated by commas, no comma after the last word in a list. If the file is broken, apps simply keep the previous list.


## config.json (update reminders)
The apps read `config.json` every time they open (when online).
- `latestVersionCode` (Android) / `latestVersion` (iPhone): if the phone has an older version, it shows "Update available" with a Later button.
- `minVersionCode` / `minVersion`: if the phone is older than this, the app is blocked until the person updates. Use this only when an old version must stop working (for example, when subscriptions start).
- Raise these numbers only **after** the new version is live, otherwise people get asked to update to something that doesn't exist yet.
- After the app is on the App Store, replace `idXXXXXXXXXX` with your real App Store ID.

## Website (privacy policy and support)
`index.html`, `privacy.html` and `support.html` are the BirrWise website. Turn it on in this repo: Settings → Pages → Branch: main, folder: / (root) → Save. After a minute the pages are at:
- https://abicakeu-a11y.github.io/birrwise-data/privacy.html (Privacy Policy URL for the App Store)
- https://abicakeu-a11y.github.io/birrwise-data/support.html (Support URL)

Replace `YOUR_EMAIL_HERE` in privacy.html and support.html with your support email first.
