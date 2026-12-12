# Dailies: the plan

An iOS app for logging what you watch, ranking it, and browsing it by genre. Poster-first and editorial. No social features of any kind. It's Monica's personal practice app: nobody else will install it, and it won't be sold. It's built so that it could work for 10 or more people, which is why accounts are covered below.

This doc covers what the app does, the screens, how ranking works, how TV fits in, the visual direction, where data lives, accounts and getting it onto other people's phones, and the tech stack. Open questions are at the end.

## What it does

1. **Log** a movie or TV season: date watched, my ranking, an optional note, optional rewatch flag.
2. **Rank** everything I've logged into one ordered list per type (movies, TV), with a score derived from the order.
3. **Browse by genre**, with my own ranking inside each genre.
4. **Look good doing it.** The posters and backdrops carry the app. Text stays sparse and well set.

Plus a watchlist, a diary, and a few stats. Those are cheap to build once logging exists.

## Screens

There are four tabs, plus a few screens you reach from them.

| Tab | What's on it |
|---|---|
| **Diary** | My watches in date order, grouped by month. Each month opens with a large headline ("November — 14 films, 3 seasons") and a poster wall. Tap a poster to see the entry. |
| **Rankings** | My full ordered list. Switch between Movies and TV. Filter by genre, decade or year watched. The top 10 get large poster cards. Everything below that is a dense list with rank number, title, year and score. |
| **Genres** | A grid of genre tiles. Each tile is a collage of my top posters in that genre, with the genre name set big over it. Tap in to see that genre's ranked list. |
| **Watchlist** | Things I want to see, as a poster grid. Swipe or tap to mark one as watched, which starts a log. |

Search is a button on every tab rather than its own tab. It opens a full-screen search over TMDB movies and TV.

Other screens:

- **Title page.** Full-bleed backdrop, poster, title, year, runtime, director or creator, top cast, genres, synopsis. If I've logged it: my rank, score, every watch date and my notes. For a show, a row of seasons with my rank on each one I've logged.
- **Log sheet.** Date (defaults to today), ranking (see below), note, rewatch toggle. Two or three taps for a quick log.
- **Stats.** Reached from Diary. Films and seasons per month, hours watched, top directors and actors, genre split, average score by genre. One screen, no deep dashboards.

## Ranking

There are three common ways to rank:

- **Star ratings** (Letterboxd). Fast, but everything piles up at 3.5 and 4 stars. You can't tell your 40 four-star films apart.
- **A hand-ordered list.** Precise, but dragging a new film into position 87 of 300 is a chore, and nobody keeps it up.
- **Head-to-head comparisons** (Beli). You answer "which did you like more?" a few times and the app places the film for you.

**Recommendation: head-to-head, with a tier step first.** This is how it works when logging:

1. Pick a tier: **Loved it / Liked it / It was fine / Didn't like it**. One tap.
2. The app shows the new film next to one already in that tier and asks which I liked more. It repeats this, halving the range each time (binary search). Placing a film among 100 others in a tier takes about 7 taps. Among 10, about 3 or 4.
3. The film lands in its spot. Its score (0.0 to 10.0) comes from its position: the tier sets the band (Loved 7.5–10, Liked 5–7.5, Fine 2.5–5, Didn't 0–2.5) and its place within the tier sets the number.

Why this way: it gives a real ordered list without manual dragging, and the score means something because it's relative to everything else I've seen. I can skip the comparisons ("rank later"), and the film then sits in the middle of its tier until I come back to it. I can also drag to fix the order by hand from the Rankings screen.

Movies and TV seasons are ranked in separate lists. Comparing a two-hour film to a ten-hour season doesn't give a useful answer.

Rewatches add a diary entry but don't re-rank unless I choose to.

## Genres

- Genres come from TMDB (Drama, Horror, Comedy, Science Fiction, and so on). Every title has one or more, so the genre views fill themselves.
- I can add my own **tags** on top: "A24", "comfort watch", "saw in theaters", "Criterion". Tags show up as tiles on the Genres tab next to the TMDB genres.
- Inside a genre, the list is my overall ranking filtered to that genre. A film I placed #12 overall might be #2 in Horror. There's no separate ranking to keep up.

## TV shows

TMDB covers TV fully: shows, seasons, episodes, posters for each season, cast and crew. Letterboxd doesn't do TV, so this is where Dailies can be better than it.

**Proposed default: log per season.** A season is the unit that feels like "a thing I watched." It has its own poster, its own year, and its own quality (season 1 and season 4 of a show are rarely the same). Each season is a log entry, gets ranked in the TV list, and shows up in the Diary.

- You can still log a whole show in one step ("watched all of it"). That creates an entry for each season, all in the same tier, which you can re-rank later.
- Episode-level logging (tracking which episode you're on) is left out of the first version. It turns the app into a progress tracker, which is a different job. It can come later as a "currently watching" shelf.

**This is a decision for Monica:** per season (recommended), per show, or per episode.

## Visual direction

The reference is A24 and Neon: their posters, their title cards, their Instagram. That means confident type, a lot of empty space, the image doing most of the work, and nothing that looks like a default iOS app.

- **Images first.** Posters and backdrops are large and edge to edge. The Diary month view and the Genre tiles are mostly image.
- **Type.** **PP Neue Montreal** (by Pangram Pangram) is the core font, used across its full range of weights for body text, buttons, labels and metadata (decided 2026-12-12). Metadata (year, runtime, director, rank numbers) is set small, in caps, with wide letter spacing, like film credits. The "Dailies" wordmark and big headlines stay in a serif display face (*Instrument Serif*) for contrast. That can change if Neue Montreal should carry the headlines too.
- **Color.** A near-black background and an off-white (cream, not pure white) for text. Each title page pulls its accent color from the poster, so every film's page looks a little different.
- **Texture.** A faint film-grain overlay on backdrops and the launch screen. Subtle, not a filter.
- **Motion.** The poster grows into the title page when tapped. The head-to-head screen shows the two posters side by side and the chosen one slides forward. Nothing bouncy.
- **Light mode** (palette from a reference screenshot Monica picked, 2026-12-12). Square corners, no shadows, large tight headlines.

  | Role | Color |
  |---|---|
  | Background | `#FFFFFF` |
  | Surface (cards, sheets) | `#F4F3F1` |
  | Primary / main color, text | `#0E0E0D` (warm near-black) |
  | Text secondary | `#5B5B5A` |
  | Text tertiary, placeholders | `#9B9792` |
  | Divider | `#EAEAEA` |
  | Input border | 1px `#0E0E0D` |
  | Primary button | full-width bar at the bottom, `#0E0E0D` fill, white uppercase label |
  | Secondary button | white, 1px `#0E0E0D` border |

  Field labels are small, uppercase and monospaced. The dark version is kept as an alternative.

Mockups are drawn at iPhone Pro Max size (440 × 956 points), Monica's phone, and checked at the smallest supported width (375 points). Before writing screens, I'll make a static mockup of the Diary, Rankings, Genres and a Title page so we can agree on the look first.

## Data and storage

There are two kinds of data:

1. **Film and show data** (titles, posters, cast) from the TMDB API.
2. **My data** (logs, rankings, notes, tags, watchlist) created in the app.

**My data lives on the phone, in SwiftData** (Apple's built-in database). The app keeps a small copy of each logged title's TMDB details (title, year, poster path, genres, runtime), so the Diary, Rankings and Genres screens work offline and load instantly. Full details like cast and synopsis are fetched when a title page opens and then cached.

**iCloud sync: recommended, but second.** SwiftData can sync through my private iCloud account using CloudKit with little extra code. That means a backup and the same library on an iPad. Two catches:

- CloudKit needs a paid Apple Developer account ($99 a year).
- It puts limits on how the data model is built: every field needs a default value or must be optional, and there are no "unique" constraints. The model will be written to follow those rules from day one, so turning sync on later doesn't need a migration.

**Export.** A plain CSV or JSON export of all my data from Settings, so it's never locked in.

There's no Letterboxd import. Monica has no Letterboxd history to bring over (decided 2026-12-11).

## Accounts and distribution (10+ people)

Each person needs their own private library, and the app needs to get onto their phones. There were two ways to handle accounts. **Monica picked Route A, iCloud with no sign-in (2026-12-11).** Route B is kept below for the record.

### Route A: iCloud (chosen)

Each person's data is stored in their own private iCloud space through CloudKit. The app has no sign-in screen. Whoever is signed in to iCloud on the iPhone is the account.

- **First screen:** a welcome screen with the Dailies name, a Sign in with Apple button (which gives the app your name and a stable ID, and nothing to remember), and a "Continue with just a name" option (decided 2026-12-12).
- **Account details stored:** none are required. The app can ask for a display name on first launch, used only for things like "Monica's Diary", and keep it in that person's own iCloud. No email or password is collected, so there is nothing to leak.
- **What Monica can see:** nothing of anyone else's. Each library is private to its owner, Monica included as the developer.
- **Cost:** nothing beyond the $99 developer account. Storage counts against each person's own iCloud quota, and a library of logs is tiny.
- **Limits:** iPhone and iPad only, and everyone must be signed in to iCloud. No features that cross between people, such as seeing a friend's list. That's fine, since the app is not social.
- **Build effort:** low. It's the same SwiftData model with sync turned on.

### Route B: hosted backend, Supabase (not chosen)

The app gets a real sign-up and sign-in, and everyone's data goes in one database that Monica controls. [Supabase](https://supabase.com) is the simplest fit: a hosted Postgres database with built-in accounts.

- **Account details stored:** the basics are an **email** (to sign in and reset a password), a **password**, a **display name**, and a **user ID** the system creates. Supabase's auth service handles passwords and stores only a hash, never the password itself. Sign in with Apple can be offered as well, so people don't have to make a password.
- **What Monica can see:** everything, in the Supabase dashboard. That's useful for fixing problems, but it makes her responsible for other people's data.
- **Cost:** Supabase's free tier easily covers 10–50 people. Free projects pause after a week with no activity and need a click to wake up. Check current limits before choosing.
- **Extra work:** sign-up, sign-in, password reset and account-deletion screens (Apple requires an in-app way to delete an account), access rules so each person sees only their own rows, and offline caching on the phone. It's roughly two to three weeks more work than Route A.
- **Good for:** an Android or web version later, or features shared between people.

Route A gives every person a private, backed-up library without anyone storing their email or password, and it's much less to build. Route B is the way to go later if Android, web, or shared features become wanted.

### Getting it onto 10+ phones

- **TestFlight** is Apple's beta-testing app and the practical way to do this. It needs the **$99/year Apple Developer account**. You upload a build from Xcode, then invite people by email or send a public link. Up to 10,000 external testers are allowed. Each build works for 90 days, so you upload a fresh one at least every three months. The first build sent to external testers goes through a short Apple review.
- **Without the paid account**, the app only runs on phones you plug into your Mac, and it stops opening after 7 days. That's fine for building and testing on your own phone, but not for 10 people.
- **The App Store** isn't needed. TestFlight covers a private group indefinitely, as long as you keep uploading builds.

## Tech stack

| Part | Choice | Why |
|---|---|---|
| Language and UI | **Swift and SwiftUI** | Native iOS, the best scrolling and image performance, and full control over the look. |
| Storage | **SwiftData**, with **CloudKit** sync (Route A) | Built in, no server to run, sync is close to free. Route B would swap in Supabase. |
| Movie and TV data | **TMDB API** (v3, with a read access token) | Free for non-commercial use, covers movies and TV, has high-quality images. |
| Images | **Nuke** (Swift package) | Image loading with memory and disk caching. Matters a lot for a poster-heavy app. Plain `AsyncImage` doesn't cache well enough. |
| Fonts | PP Neue Montreal (free download) plus Instrument Serif | See Visual direction. |
| Minimum iOS | The current iOS release and the one before it | Covers the phones of a small group of people without supporting old versions. |

With Route A there's no backend and no account system. The app talks to TMDB and to iCloud only.

**TMDB rules to follow:** TMDB's terms require crediting them with their logo and the line "This product uses the TMDB API but is not endorsed or certified by TMDB," for example on an About screen. The API key goes in a config file that's left out of git.

**Building it requires a Mac with Xcode.** Monica has one (confirmed 2026-12-11). See Accounts and distribution for what the $99 developer account adds.

## Build order

1. **Mockups.** Static designs for the main screens, to settle the look.
2. **Foundation.** Xcode project, TMDB client, search, title page.
3. **Logging and Diary.** Log sheet, SwiftData models, Diary tab.
4. **Ranking.** Tiers, head-to-head placement, Rankings tab, manual reorder.
5. **Genres and tags.** Genres tab, genre-filtered rankings, custom tags.
6. **TV.** Seasons on the title page, season logging, TV ranking list.
7. **Watchlist, stats, export.**
8. **iCloud sync, display name on first launch, then TestFlight** for other people.

Each step is a working app you can use. You could start logging real watches after step 3.

## Open questions

1. **Will you get the $99 Apple Developer account?** It isn't needed to start building, but it's required to get the app onto other people's phones.
2. **TV: per season, per show, or per episode?** Recommended: per season.
3. **Ranking: head-to-head with tiers, or plain star ratings?** Recommended: head-to-head.

Answered: Monica has a Mac with Xcode. She has no Letterboxd history, so there's no import. Accounts use iCloud with no sign-in.
