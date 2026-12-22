# josearellanom.com

Personal academic website of Jose Arellano Martorellet. Plain HTML and CSS, no build step, hosted free on GitHub Pages.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | About page: the blue intro band (header, "Hello!", bio, "See my research" button, contact links, photo), then "Lately" (Now plus dated news) and "Questions that drive my work" |
| `research.html` | Publications and working papers |
| `cv.html` | Education, experience, awards and grants, presentations, teaching, public writing, skills |
| `experiments.html` | Experiments 101 FAQ for practitioners: collapsible questions, interactive figures, and a sample size calculator (two groups, yes-or-no outcome). `images/type-errors.webp` is the Type I/II illustration |
| `experiments-es.html` | Spanish version of the Experiments 101 FAQ. When you change the English page, make the same change here |
| `tennis.html` | Hidden tennis game (opened by clicking the small gold dot next to the photo) with a top-5 leaderboard stored in Firebase |
| `_paused/guess.html` | **Paused.** Hidden guessing game (opened by clicking a small teal ⅔ next to the photo): guess two-thirds of the average, one guess per visitor per monthly round, guesses stored in Firebase |
| `style.css` | All colors, fonts, and spacing (colors are at the top) |
| `images/` | `portrait.webp` (cut-out photo on the About page), `profile.jpg` (photo shown when the site is shared on social media), `favicon.png`, `favicon-32.png` and `apple-touch-icon.png` (browser-tab and phone home-screen icon: the scientist emoji from Noto Emoji, Apache License 2.0), `favicon-tennis.svg` (tab icon on the tennis page), `favicon-guess.svg` (tab icon on the guessing game), `face.png` (face on the computer's paddle in the game) |
| `sitemap.xml`, `robots.txt` | Tell search engines which pages to index. If you add a new page, add its address to `sitemap.xml` |
| `alma.html` | Private Spanish page for guessing Alma's birth date (link only; see the section near the end) |
| `CNAME` | Tells GitHub Pages to serve the site at josearellanom.com. Don't delete it |

## Before you publish

1. **Photo:** the About page uses `images/portrait.webp`, a photo with the background removed. `images/profile.jpg` is only used for link previews on social media.
2. **CV (later):** save your CV as `cv.pdf` in the main folder, then in `cv.html` remove the `<!--` and `-->` around the "Download full CV" line.

You can preview the site anytime by double-clicking `index.html`.

## Put it online (one-time setup, about 20 minutes)

### 1. GitHub

1. Create a free account at github.com.
2. Click **New repository**. Name it `josearellanom.github.io` (replace `josearellanom` with your username if it differs). Make it **Public**. Create it.
3. On the empty repository page, click **uploading an existing file**. Drag in everything *inside* this folder (the files and the `images` folder, not the folder itself). Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

### 2. Porkbun

1. Log in, go to **Domain Management**, and find josearellanom.com.
2. Turn off the free **Link In Bio** service on the domain (it currently redirects your domain to an l.ink page).
3. Open **DNS** for the domain. Delete any existing records for the root domain or `www` that point to Porkbun's parking or link pages (A, ALIAS, or CNAME records). Leave the email-forwarding (MX) records alone if you set up forwarding.
4. Add these records:

| Type | Host | Answer |
|---|---|---|
| A | *(leave blank)* | 185.199.108.153 |
| A | *(leave blank)* | 185.199.109.153 |
| A | *(leave blank)* | 185.199.110.153 |
| A | *(leave blank)* | 185.199.111.153 |
| CNAME | www | `yourusername.github.io` |

### 3. Finish in GitHub

1. Back in **Settings → Pages**, the custom domain should already read `josearellanom.com`. If not, type it in and save.
2. Wait for the DNS check to turn green (minutes to a few hours).
3. Tick **Enforce HTTPS** once it becomes clickable (can take up to a day).
4. Recommended: in your account **Settings → Pages → Add a domain**, verify josearellanom.com. This stops anyone else from claiming your domain on GitHub.

## Editing later

- On github.com, open a file, click the pencil icon, make the change, and click **Commit changes**. The live site updates within a minute or two.
- To add a paper, copy an `<article class="entry"> … </article>` block in `research.html` and edit it. Comments in the files mark where things go.
- A paper's status ("Under review", "Working paper, 2026") is the `<span class="status">` line above its title.
- **Themes:** each paper lists its themes twice: in `data-themes="…"` on its `<article>` (any of `attention`, `credibility`, `action`; this drives the filter buttons) and as colored names in its `<ul class="themes-tags">`. Theme colors are `--t-attention`, `--t-credibility` and `--t-action` at the top of `style.css`. On the About page each theme name links to the Research page filtered to that theme (`research.html?theme=action`).
- **Lately** on the About page: each item is a `<dt>` ("Now" or a year) followed by a `<dd>` (the text). Add new items at the top, under "Now", and drop old ones when the list gets long.
- The header and footer are repeated on each page. If you change one (for example, adding a nav link), change it on all three.
- The moon/sun button next to the name switches light and dark mode and remembers each visitor's choice. Dark-mode colors are defined twice near the top of `style.css` (once for the device setting, once for the button); change both when editing them.
- After editing `style.css`, bump the number in `style.css?v=12` (to `v=13`, and so on) in every HTML file, so visitors' browsers load the new version instead of an old cached copy.
- To change colors, edit the variables at the top of `style.css`: `--field` is the soft blue band behind the intro, `--accent` the brick red of links and the "!" in Hello!, `--ink` the text. Headings and buttons use Public Sans; reading text (bio, questions, paper summaries) uses Newsreader.

## Tennis leaderboard

- The leaderboard is stored in a free Firebase (Firestore) database, in a collection called `scores`.
- The connection settings are the `firebaseConfig` block near the top of the script in `tennis.html`. While `apiKey` is empty, the game still works but scores are not saved.
- To remove an unwanted entry, open the Firebase console → Firestore Database → `scores`, and delete the document. Visitors cannot edit or delete scores.
- **Paddle arms:** the player's paddle has two hinged arms (Q/A keys, Space for the nearest, or buttons under the court on phones). At rest they are part of the paddle, so it matches the computer's paddle length. A flicked arm smashes the ball at a steep angle; a point won that way counts double. Settings are the `ARM_` constants near the top of the game script (`ARM_LEN` = 26 px, `ARM_COOLDOWN` = 1 s, `ARM_POINTS` = 2).

## Guessing game (paused)

The game is switched off: the page lives in `_paused/`, which GitHub Pages does not publish, and the ⅔ link in `index.html` is commented out. To turn it back on, move `_paused/guess.html` to the main folder, uncomment the link, and check `FIRST_ROUND` near the top of its script.

`guess.html` uses the same Firebase project as the tennis leaderboard, in a collection called `guesses`. Each guess stores the round (for example `2026-11`), the number, an optional name, and the time.

- **Rounds** are calendar months, Eastern time. The first round runs from launch to October 31, 2026 (`FIRST_ROUND` near the top of the script). Each browser gets one guess per round.
- **Winners** are worked out when the page loads: the guess closest to two-thirds of that round's average wins (ties go to whoever guessed first). Guesses sent after a round closed are ignored.
- **Removing a guess:** in the Firebase console, open Firestore Database → `guesses` and delete the document.
- **Firestore rules:** the `guesses` block below must be inside your rules, next to the `scores` block:

```
match /guesses/{id} {
  allow read: if true;
  allow create: if request.resource.data.keys().hasOnly(['round', 'guess', 'name', 'createdAt'])
    && request.resource.data.round is string
    && request.resource.data.round.matches('^20[0-9]{2}-[0-9]{2}$')
    && request.resource.data.guess is int
    && request.resource.data.guess >= 0 && request.resource.data.guess <= 100
    && request.resource.data.name is string
    && request.resource.data.name.size() <= 16
    && request.resource.data.createdAt == request.time;
  allow update, delete: if false;
}
```

## "Have another question?" box (removed)

The question box was taken off both Experiments 101 pages. Questions already sent stay in Firebase under `questions` (Firestore Database → Data). The `questions` block in the Firestore rules can stay or be deleted; nothing on the site writes to it now.

## "Nudge Richard Thaler"

Below question 8 on both Experiments 101 pages. Clicking the finger nudges the photo (`images/thaler.webp`, a background-removed crop of a Wikimedia Commons photo) and shows a quote; the two quotes alternate, and both are listed in Sources. The shared nudge count (English and Spanish together) is one Firebase document, `counters/thaler`, with a single field `count`. To reset it, edit or delete that document in the console. Firestore rules for it:

```
match /counters/{id} {
  allow read: if id == 'thaler';
  allow create: if id == 'thaler' && request.resource.data.keys().hasOnly(['count'])
    && request.resource.data.count == 1;
  allow update: if id == 'thaler' && request.resource.data.keys().hasOnly(['count'])
    && request.resource.data.count == resource.data.count + 1;
  allow delete: if false;
}
```

## Visitor stats

Visits are counted with GoatCounter (no cookies). Dashboard: https://josearellanom.goatcounter.com. The snippet is the last `<script>` before `</body>` on index, research, cv, experiments, experiments-es, and tennis. Add the same line to any new page you want counted.

## "¿Cuándo llegará Alma?" (private page)

`alma.html` is a Spanish page where family and friends guess Alma's birth date. It is not linked from the site, not listed in `sitemap.xml`, and asks search engines not to index it, so people reach it only through the link josearellanom.com/alma.html. (The file is still visible to anyone who browses this public GitHub repository.)

- Guesses are stored in Firebase, collection `alma` (name, date, time sent). To remove one, delete its document in the Firebase console.
- The date range and due date are `START`, `END` and `DUE` at the top of the page's script.
- The two sticker faces at the top are `images/alma/her.webp` and `images/alma/him.webp`.
- **Firestore rules:** the `alma` block below must be inside your rules, next to the `scores` block:

```
match /alma/{id} {
  allow read: if true;
  allow create: if request.resource.data.keys().hasOnly(['name', 'date', 'createdAt'])
    && request.resource.data.name is string
    && request.resource.data.name.size() > 0 && request.resource.data.name.size() <= 60
    && request.resource.data.date is string
    && request.resource.data.date.matches('^20[0-9]{2}-[0-9]{2}-[0-9]{2}$')
    && request.resource.data.date >= '2026-12-22' && request.resource.data.date <= '2027-01-15'
    && request.resource.data.createdAt == request.time;
  allow update, delete: if false;
}
```
