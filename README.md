# JOD workout history site

The page the mirror's QR code opens. One file (`index.html`) plus an icon, no build step,
no libraries. It reads the workout packed into the link after `#w=` (format: `export.py`),
saves it in that phone's browser storage, and shows totals, progress charts (heaviest
dumbbell, reps, good-form %) and the workout history. It makes no network requests and
stores nothing anywhere but the phone.

## Put it on GitHub Pages (once, ~5 minutes)

The mirror repo is private, and on a free GitHub account Pages only publishes from a
**public** repo. So the site gets its own small public repo. It only holds this page's
code: no workout data ever goes into it.

1. On github.com, signed in as the account that should own it (the mirror's default
   address assumes **534gredgdfg**): **New repository** → name it `jod-workouts` →
   **Public** → tick **Add a README** → **Create repository**.
2. **Add file → Upload files**, drag in `index.html` and `icon-180.png` from this folder,
   then **Commit changes**.
3. **Settings → Pages**. Under *Build and deployment*: Source **Deploy from a branch**,
   Branch **main**, folder **/ (root)** → **Save**.
4. Wait a minute or two, then refresh that page: it shows
   *"Your site is live at https://534gredgdfg.github.io/jod-workouts/"*. Open it on a
   phone: you should see "No workouts saved here yet".

Or from a terminal:
```
gh repo create jod-workouts --public --clone && cd jod-workouts
cp ~/mirror/site/index.html ~/mirror/site/icon-180.png .
git add . && git commit -m "workout history site" && git push
gh api -X POST repos/{owner}/jod-workouts/pages -f "source[branch]=main" -f "source[path]=/"
```

**Different account or repo name?** The address becomes
`https://<account>.github.io/<repo>/`. Put that one line in `export_url.txt` in the mirror
repo (commit it), and the mirror's QR codes point there. Nothing else changes.

**Updating the page later:** edit `site/index.html` here, then upload it to the
`jod-workouts` repo again (step 2). Pages republishes in about a minute.

## Using it

- Finish a workout on the mirror with a **T-pose held 5 s** (or key **e**). Scan the QR
  code with the phone's camera and open the link. "Workout saved ✓" appears.
- Scanning the same code twice doesn't add it twice. A badly read code is rejected
  ("didn't read correctly"), never half-saved.
- **Keep using the same browser.** Each browser keeps its own copy. On iPhone, an icon
  added to the Home Screen gets storage separate from Safari, so it would look empty;
  a Safari bookmark is fine.
- **Back up** downloads a JSON file; **Restore a backup** merges one back in (duplicates
  skipped). Safari can delete a site's stored data if the site isn't opened for a while
  (7 days of Safari use without a visit), so back up now and then. Every new workout
  scan counts as a visit.
- **Preview with sample data** shows six weeks of made-up workouts without saving
  them: handy for showing the page before anyone has used the mirror.

## What was tested

Headless Chrome (desktop engine, phone-sized window) against a local copy, with links
made by `export.py`: empty state; a link saves the exact workout and clears itself from
the address bar; the totals; a repeat scan isn't added twice; a second workout draws a
two-point weight chart; a truncated or corrupted link is rejected and nothing is stored;
backup downloads both workouts and restore brings them back after the storage is wiped;
the sample preview doesn't touch storage; no JavaScript errors.

Not tested: a real iPhone or Android phone, the phone camera's QR scanning of the mirror
screen, and GitHub Pages itself. Check all three once the repo is up.
