# Project status — what is shipped, what was removed, what must change

The source of truth for what the app does **in the store build**, and for what has to be updated
before that changes. Keep it current: a PR that ships or removes a feature updates this file in
the same change. Store copy lives in [store-listing.md](store-listing.md); the release
process in [release.md](release.md).

## Shipped (v1)

- **Episode library** — every episode, grouped by season
- **Bilingual synced transcripts** — Farsi + English, following playback
- **Full-text search** — across every transcript
- **Tap-to-define glossary** — blockchain terms explained inline
- **Chapters** — jump between topics
- **Bookmarks / resume** — bookmark an episode or a timestamped moment with a note; pick up where
  you left off
- **Player** — stream audio or video, with archive.org as the audio fallback
- **Offline downloads** — audio for every episode, video where an archive.org video exists
- **Light / dark themes + RTL** — full right-to-left Persian interface
- **Deep links** — Universal Links (iOS) / App Links (Android)
- **Coin flip** — opened from a visible, labelled button at the end of Settings → About. That
  button is its only entry point, on purpose: it must never be gated behind a hidden gesture
  again (the old four-taps-on-the-version trigger was rejected under Guideline 5.6).
- **Website + content pipeline** — with a CI drift guard against stale derived content

Since v1.1.0 the layout also adapts to iPad and large Android tablets / foldables: content sits in
a centred, max-width column (see `src/theme/responsive.ts`) instead of stretching edge to edge.

## Not in the app (removed)

**Login and community features** — GitHub sign-in, comments, questions, cloud bookmark sync, and
the Supabase backend behind them.

They used to ship switched off behind a `communityEnabled` flag. Apple rejected that under
Guideline 5.6 (hidden features), so the code was deleted: it is not in the repository's app source
and not in the compiled bundle. There are no feature flags in the app.

In every build there is therefore:

- **NO** sign-in UI
- **NO** account creation
- **NO** Supabase client or any other backend SDK
- **NO** user data collected

What was removed, where it is in git history, and how to bring it back is in
[COMMUNITY_FEATURES.md](COMMUNITY_FEATURES.md).

## Store compliance snapshot (v1)

| Item                    | Status                                                              |
| ----------------------- | ------------------------------------------------------------------- |
| Apple App Privacy       | **Data Not Collected**                                              |
| Google Play Data Safety | **No data collected or shared**                                     |
| Account deletion        | Not needed — there are no accounts                                  |
| Sign in with Apple      | Not required — no third-party login is shown                        |
| Donations               | Kept: external Stripe link (`buy.stripe.com`), opens in the browser |

## Roadmap (future versions)

- **Archive.org, remaining work** — audio already falls back to each episode's
  archive.org item (`archiveAudioUrl`, resolved at build time; see `audioSourceFor` in
  `src/player/controller.ts`), and downloads use it (audio for specials, `archiveVideoUrl`
  for offline video). Still open: stream `archiveVideoUrl` when YouTube is unavailable, and
  surface the item as an alternative download / view link on the episode screen and share
  sheet.
- **MCP server** — expose the podcast corpus (episodes, transcripts, glossary, search) as an
  MCP server wrapping `content/`, so agents can query the show without the app.

## If community features come back, you MUST do this in the same release

Do not ship a build that contains the community code until every item below is done. The full
list, with the steps, is in [COMMUNITY_FEATURES.md](COMMUNITY_FEATURES.md).

- [ ] **(a) In-app Account Deletion** — required by Apple guideline 5.1.1(v) and by Google Play.
- [ ] **(b) Login options including Sign in with Apple** (Apple guideline 4.8), alongside
      GitHub / Google.
- [ ] **(c) User-generated content safeguards** (Apple guideline 1.2) — terms acceptance, content
      filtering, report abuse, block user, published contact.
- [ ] **(d) Privacy declarations** — flip the Apple App Privacy labels and the Play Data Safety
      form to declare the collected data: email + user id via Supabase, linked to identity.
- [ ] **(e) Age rating** — re-review it (user-generated content changes the answers).

The code must be either in the build and visible to App Review, or not in the build at all. Never
ship it switched off behind a flag, a remote config or an over-the-air update (guideline 5.6).

Then update this file and [store-listing.md](store-listing.md) (the "App Privacy / Data Safety"
line) to match.
