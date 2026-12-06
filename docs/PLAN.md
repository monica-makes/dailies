# Dailies: the plan

A personal iOS app for logging what I watch, ranking it, and browsing it by genre. Poster-first and editorial. No social features of any kind.

This doc covers what the app does, the screens, how ranking works, how TV fits in, the visual direction, where data lives, and the tech stack. Open questions are at the end.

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
- **Type.** A serif display face for titles and headlines, set large and tight. A plain grotesk for body text. A monospaced face, small and in caps, for metadata (year, runtime, director, rank numbers), like film credits. Free options that fit: *Instrument Serif* or *Fraunces* for display, *Inter* for body, *JetBrains Mono* or *IBM Plex Mono* for metadata. All are open-licensed and can ship in the app.
- **Color.** A near-black background and an off-white (cream, not pure white) for text. Each title page pulls its accent color from the poster, so every film's page looks a little different.
- **Texture.** A faint film-grain overlay on backdrops and the launch screen. Subtle, not a filter.
- **Motion.** The poster grows into the title page when tapped. The head-to-head screen shows the two posters side by side and the chosen one slides forward. Nothing bouncy.
- **Dark mode only** at first. It suits the look, and it halves the design work.

Before writing screens, I'll make a static mockup of the Diary, Rankings, Genres and a Title page so we can agree on the look first.

## Data and storage

There are two kinds of data:

1. **Film and show data** (titles, posters, cast) from the TMDB API.
2. **My data** (logs, rankings, notes, tags, watchlist) created in the app.

**My data lives on the phone, in SwiftData** (Apple's built-in database). The app keeps a small copy of each logged title's TMDB details (title, year, poster path, genres, runtime), so the Diary, Rankings and Genres screens work offline and load instantly. Full details like cast and synopsis are fetched when a title page opens and then cached.

**iCloud sync: recommended, but second.** SwiftData can sync through my private iCloud account using CloudKit with little extra code. That means a backup and the same library on an iPad. Two catches:

- CloudKit needs a paid Apple Developer account ($99 a year).
- It puts limits on how the data model is built: every field needs a default value or must be optional, and there are no "unique" constraints. The model will be written to follow those rules from day one, so turning sync on later doesn't need a migration.

**Export.** A plain CSV or JSON export of all my data from Settings, so it's never locked in.

**Letterboxd import.** Letterboxd lets you export your account as CSV files (diary, ratings, watchlist). If I have a Letterboxd history, Dailies can import it, match each film to TMDB, and bring its star rating in as a starting tier.

## Tech stack

| Part | Choice | Why |
|---|---|---|
| Language and UI | **Swift and SwiftUI** | Native iOS, the best scrolling and image performance, and full control over the look. |
| Storage | **SwiftData**, with **CloudKit** sync later | Built in, no server to run, sync is close to free. |
| Movie and TV data | **TMDB API** (v3, with a read access token) | Free for non-commercial use, covers movies and TV, has high-quality images. |
| Images | **Nuke** (Swift package) | Image loading with memory and disk caching. Matters a lot for a poster-heavy app. Plain `AsyncImage` doesn't cache well enough. |
| Fonts | Bundled open-license fonts | See Visual direction. |
| Minimum iOS | The current iOS release and the one before it | No need for older versions on a personal app. |

There's no backend and no account system. The app talks to TMDB and to iCloud only.

**TMDB rules to follow:** TMDB's terms require crediting them with their logo and the line "This product uses the TMDB API but is not endorsed or certified by TMDB," for example on an About screen. The API key goes in a config file that's left out of git.

**Building it requires a Mac with Xcode.** You can run it on your own iPhone with a free Apple ID, but the app stops opening after 7 days until you reinstall it from Xcode. The $99 developer account removes that limit, gives TestFlight for installing over the air, and is needed for iCloud sync.

## Build order

1. **Mockups.** Static designs for the main screens, to settle the look.
2. **Foundation.** Xcode project, TMDB client, search, title page.
3. **Logging and Diary.** Log sheet, SwiftData models, Diary tab.
4. **Ranking.** Tiers, head-to-head placement, Rankings tab, manual reorder.
5. **Genres and tags.** Genres tab, genre-filtered rankings, custom tags.
6. **TV.** Seasons on the title page, season logging, TV ranking list.
7. **Watchlist, stats, export.**
8. **iCloud sync and Letterboxd import.**

Each step is a working app you can use. You could start logging real watches after step 3.

## Open questions

1. **Do you have a Mac with Xcode?** The native build needs one. If not, the fallback is a cross-platform app (React Native with Expo) that can be built in the cloud, but it would give up some of the polish this plan is aiming for.
2. **Do you have, or want, the $99 Apple Developer account?** It's not needed to start. It's needed for TestFlight, for no 7-day reinstalls, and for iCloud sync.
3. **TV: per season, per show, or per episode?** Recommended: per season.
4. **Ranking: head-to-head with tiers, or plain star ratings?** Recommended: head-to-head.
5. **Do you have Letterboxd history to import?** If yes, the import moves up in the build order.
