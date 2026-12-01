# Community features — removed from the app, and how to bring them back

The login and community layer was **removed from the codebase** for the App Store resubmission.
None of it is compiled into the app any more. This file is the trail back: what was removed, why,
where it lives in git history, and what has to ship together with it before it may return.

## Why it was removed

Apple rejected the app under **App Store Review Guideline 5.6** ("features that appear to have been
intentionally hidden during the review process"). The community code was switched off, but it still
shipped in the binary:

- `communityEnabled` in `src/lib/flags.ts` was `false` in store builds, so no UI was reachable.
- The modules were still statically imported (`src/app/episode/[id].tsx`, `src/screens/SettingsTab.tsx`)
  and the routes `src/app/questions.tsx` and `src/app/auth/callback.tsx` were still picked up by
  expo-router. Metro therefore bundled all of it: the comments pane, the questions screen, the GitHub
  OAuth flow, the Supabase client and every related string.

A flag does not remove code from a bundle. **Store builds must not contain dormant or hidden
features**, so the code was deleted rather than gated.

## What was removed

| Feature             | What it did                                                                             |
| ------------------- | --------------------------------------------------------------------------------------- |
| GitHub sign-in      | OAuth (PKCE) through the system browser, session kept by the Supabase SDK               |
| Minute comments     | Timestamp-anchored comments on an episode, in a "Discussion" tab, with realtime updates |
| Questions           | Questions and topic suggestions for the next episode, with upvotes                      |
| Cloud bookmark sync | Two-way, last-write-wins sync of local bookmarks to the signed-in account               |
| Supabase backend    | Schema, RLS policies, grants, triggers and local CLI config                             |

### Files

Last commit that contains the code: **`d5e51ce035dde9eecae2cf4cd62f38eed0ff4dbf`** (`main`, v1.3.5).
It was removed by the commit titled _"Remove login/community features from store build (Apple 5.6
compliance)"_ — find it with `git log --diff-filter=D --oneline -- src/community`.

Deleted:

| Path                                          | Was                                                                     |
| --------------------------------------------- | ----------------------------------------------------------------------- |
| `src/community/supabase.ts`                   | Lazily created Supabase client                                          |
| `src/community/auth.ts`                       | `signInWithGitHub`, `signOut`, `useSession`, `displayName`              |
| `src/community/api.ts`                        | Comments, questions, votes, `syncBookmarks`                             |
| `src/community/CommentsPane.tsx`              | The episode "Discussion" tab                                            |
| `src/community/QuestionsScreen.tsx`           | The questions screen                                                    |
| `src/app/questions.tsx`                       | Route `/questions`                                                      |
| `src/app/auth/callback.tsx`                   | Route `/auth/callback` (OAuth redirect `shiryakhat://auth/callback`)    |
| `src/lib/flags.ts`                            | `communityEnabled`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`                 |
| `supabase/README.md`                          | Backend provisioning guide                                              |
| `supabase/config.toml`                        | Supabase CLI config                                                     |
| `supabase/migrations/20261114000000_init.sql` | The schema (kept verbatim in the [appendix](#appendix-supabase-schema)) |

Edited:

| Path                          | Change                                                                                                                                                                                                                                        |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/app/episode/[id].tsx`    | No `CommentsPane`, no `discussion` pane                                                                                                                                                                                                       |
| `src/screens/SettingsTab.tsx` | No Community group (neither the sign-in group nor the "not enabled" note)                                                                                                                                                                     |
| `src/app/_layout.tsx`         | No `questions` stack screen                                                                                                                                                                                                                   |
| `src/state/bookmarks.ts`      | No `replaceAll` action (only the sync used it)                                                                                                                                                                                                |
| `src/i18n/en.ts`, `fa.ts`     | Removed `discussion`, `community`, `communityOff`, `signInGithub`, `signOut`, `signedInAs`, `syncBookmarks`, `synced`, `questions`, `askPlaceholder`, `kindQuestion`, `kindTopic`, `send`, `commentPlaceholder`, `noComments`, `signInToPost` |
| `package.json`                | Removed `@supabase/supabase-js` (`^2.119.0`) and `expo-auth-session` (`~58.0.18`)                                                                                                                                                             |
| `.env.example`                | Removed the three variables below                                                                                                                                                                                                             |
| `eslint.config.js`            | Removed the `supabase/*` ignore                                                                                                                                                                                                               |

Kept on purpose: `expo-web-browser` (the donate link in `src/lib/support.ts` opens with it),
`react-native-webview` (coin flip and the YouTube player), `expo-linking` (peer dependency of
expo-router), `expo-crypto` (bookmark ids), and the generic JSON helpers in `src/lib/cache.ts`
(`readCachedJson`, `writeCachedJson`, `withCachedFallback`). The helpers have no caller in the app
right now; the comment and question lists were their only users.

Bookmarks still carry `updatedAt` / `deletedAt` (soft delete). That is the local data format, and it
is what a future sync would merge on.

### Environment variables that drove it

```sh
EXPO_PUBLIC_COMMUNITY_ENABLED=true          # the flag; anything else meant off
EXPO_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=<anon / publishable key>
```

All three had to be set for `communityEnabled` to be true. None of them is read anywhere now. If
they exist in an EAS environment, delete them (`eas env:list --environment production`).

## How to re-enable

### Prerequisites — these ship in the same release, not later

Re-enabling adds accounts and user-generated content. Apple will reject it again unless all of this
is in the same build:

- [ ] **Sign in with Apple, next to GitHub** — Guideline 4.8: an app that offers a third-party login
      must offer an equivalent privacy-preserving option.
- [ ] **User-generated content safeguards** — Guideline 1.2, all five:
  - [ ] a EULA / terms that the user accepts before posting, stating no tolerance for objectionable
        content or abusive users
  - [ ] a method for filtering objectionable content
  - [ ] a control to report abuse on every comment and question
  - [ ] a way to block an abusive user
  - [ ] published contact information, in the app and on the support page
- [ ] **In-app account deletion** — Guideline 5.1.1(v), and Google Play's account-deletion policy.
- [ ] **Privacy declarations** — App Privacy labels and the Play Data Safety form change from "Data
      Not Collected" to the data actually collected (email and user id, linked to identity, plus the
      content users post). Update the privacy policy on the site and
      [store-listing.md](store-listing.md).
- [ ] **Age rating** — answer the questionnaire again; user-generated content changes it.
- [ ] **Backend gaps noted when this was written** — rate limiting / spam protection and a
      report-content flow did not exist yet. Moderation was dashboard-only.
- [ ] **App Review access** — a demo account and review notes that walk through the feature.

### It must be a build-time inclusion, never a hidden switch

To stay compliant with 5.6:

- The feature is either **in the build and visible to the reviewer**, or **not in the build**.
- Do **not** bring back `communityEnabled` as a way to ship the code switched off, and never drive it
  from a remote config, a server response or an over-the-air update. An `eas update` that turns on
  functionality the reviewer never saw is the same violation.
- If the work is not ready for a release, keep it on a branch. Do not merge it to `main` behind a flag.

### Steps

1. Restore the code from the last commit that had it:

   ```sh
   git checkout d5e51ce035dde9eecae2cf4cd62f38eed0ff4dbf -- \
     src/community src/app/questions.tsx src/app/auth supabase
   ```

   Do not restore `src/lib/flags.ts` as it was. Keep only the two credentials
   (`SUPABASE_URL`, `SUPABASE_ANON_KEY`) and drop `communityEnabled`, including its uses in
   `src/community/supabase.ts`.

2. Re-apply the edits listed under [Files](#files), using the removal commit's diff as the guide
   (`git show <removal-commit> -- src/app/episode/\[id\].tsx src/screens/SettingsTab.tsx src/app/_layout.tsx src/state/bookmarks.ts src/i18n`).
   Wire the Discussion tab and the Community group unconditionally.

3. Reinstall the dependencies with versions that match the current SDK:

   ```sh
   npx expo install @supabase/supabase-js
   ```

   `expo-auth-session` was declared but never imported; the OAuth flow used
   `WebBrowser.openAuthSessionAsync` from `expo-web-browser`. Add it back only if the new sign-in
   code needs it. Sign in with Apple needs `expo-apple-authentication` and its config plugin.

4. Provision the backend: create the Supabase project, apply the schema from the
   [appendix](#appendix-supabase-schema) (or from the restored `supabase/` directory) with
   `npx supabase db push`, enable the GitHub and Apple providers, and add
   `shiryakhat://auth/callback` to the redirect allow list. The restored `supabase/README.md` has
   the full walkthrough.

5. Set `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` in `.env.local` and in the EAS
   `production` environment (`eas env:create`). They are public by design. The service role key must
   never be in the app or in an `EXPO_PUBLIC_*` variable.

6. Build every item under [Prerequisites](#prerequisites--these-ship-in-the-same-release-not-later).

7. Update [STATUS.md](STATUS.md), [store-listing.md](store-listing.md), the README and this file,
   then submit with review notes and a demo account.

### Rules the client must follow

Privileges in the schema are column-scoped:

| Table             | Client may write                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------- |
| `profiles`        | update `username`, `avatar_url` of own row                                                |
| `bookmarks`       | everything on own rows (upsert is fine); `updated_at` is always set by the server         |
| `minute_comments` | insert `id, user_id, episode_id, time_sec, body`; update `body`; delete own               |
| `questions`       | insert `id, user_id, kind, body, episode_id`; update `kind, body, episode_id`; delete own |
| `question_votes`  | insert `question_id, user_id`; delete own                                                 |

Sending any other column (for example `created_at`, `status`, `upvote_count`), or using `.upsert()`
on `minute_comments` / `questions` / `question_votes`, fails with `42501 permission denied`.
`user_id` can be omitted everywhere; it defaults to the signed-in user.

## How to check that a build is clean

Export a production bundle and search it. The count must be 0:

```sh
npx expo export --platform ios --output-dir /tmp/syk-bundle-check
grep -ric -E "supabase|signInWithGitHub|CommentsPane|QuestionsScreen|communityEnabled|EXPO_PUBLIC_SUPABASE" /tmp/syk-bundle-check
```

## Appendix: Supabase schema

`supabase/migrations/20261114000000_init.sql`, verbatim from commit `d5e51ce`.

```sql
-- =============================================================================
-- Shir ya Khat — initial community schema
--
-- Tables (schema public):
--   profiles         public profile, auto-created from auth.users (GitHub OAuth)
--   bookmarks        private per-user cloud sync of local bookmarks (soft delete)
--   minute_comments  timestamp-anchored comments on an episode
--   questions        questions for the next episode + topic suggestions
--   question_votes   one upvote per (question, user); keeps upvote_count in sync
--
-- Security model (this is a public backend, the anon key ships in the app):
--   1. RLS is enabled on every table.
--   2. Table privileges are REVOKED first and then granted explicitly, per
--      column where it matters. RLS decides *which rows*; grants decide *which
--      columns*. Server-owned columns (questions.status, questions.upvote_count,
--      created_at on community tables, profiles.id, ...) are simply never
--      granted to client roles, so no policy mistake can expose them.
--   3. user_id defaults to auth.uid() and every INSERT/UPDATE policy has
--      WITH CHECK (user_id = auth.uid()), so it cannot be spoofed.
--   4. SECURITY DEFINER functions are trigger-only, pin search_path = '' and
--      fully qualify every object; EXECUTE is revoked from client roles.
--
-- Idempotent-friendly: safe to re-run (IF NOT EXISTS / OR REPLACE / DROP IF
-- EXISTS). Each statement that replaces an object is preceded by its drop.
-- =============================================================================


-- -----------------------------------------------------------------------------
-- profiles
-- -----------------------------------------------------------------------------
create table if not exists public.profiles (
  id          uuid primary key references auth.users (id) on delete cascade,
  username    text,
  avatar_url  text,
  created_at  timestamptz default now(),

  -- GitHub-login shaped. Keeping this strict (ASCII only) also rules out
  -- homoglyph / whitespace impersonation when users edit their own profile.
  constraint profiles_username_format
    check (username is null or username ~ '^[A-Za-z0-9_-]{1,39}$'),
  -- Only https URLs: avatar_url is rendered by other users' clients.
  constraint profiles_avatar_url_format
    check (avatar_url is null or (avatar_url ~ '^https://' and char_length(avatar_url) <= 2048))
);

comment on table public.profiles is
  'Public profile, one row per auth user. Created by trigger on auth.users.';

-- Usernames are publicly displayed and user-editable: make them unique
-- (case-insensitively) so nobody can take over another user's handle.
create unique index if not exists profiles_username_lower_key
  on public.profiles (lower(username));

-- Creates the profile row when a user signs up.
-- SECURITY DEFINER because the inserting role (supabase_auth_admin) has no
-- rights on public.profiles. Input comes from the OAuth provider and is
-- treated as untrusted: anything that would violate a constraint is nulled
-- instead of raising, because an exception here would block the sign-up.
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = ''
as $fn$
declare
  v_username text := new.raw_user_meta_data ->> 'user_name';
  v_avatar   text := new.raw_user_meta_data ->> 'avatar_url';
begin
  if v_username is null or v_username !~ '^[A-Za-z0-9_-]{1,39}$' then
    v_username := null;
  end if;

  if v_avatar is null or v_avatar !~ '^https://' or char_length(v_avatar) > 2048 then
    v_avatar := null;
  end if;

  begin
    insert into public.profiles (id, username, avatar_url)
    values (new.id, v_username, v_avatar)
    on conflict (id) do nothing;
  exception when unique_violation then
    -- Username already taken (someone renamed themselves to it first).
    -- Never block sign-up over that: create the profile without a username.
    insert into public.profiles (id, username, avatar_url)
    values (new.id, null, v_avatar)
    on conflict (id) do nothing;
  end;

  return new;
end;
$fn$;

drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();


-- -----------------------------------------------------------------------------
-- bookmarks (private; cloud copy of the device-local bookmarks)
-- -----------------------------------------------------------------------------
create table if not exists public.bookmarks (
  id          uuid primary key default gen_random_uuid(),  -- normally client-generated
  user_id     uuid not null default auth.uid() references auth.users (id) on delete cascade,
  episode_id  text not null,
  time_sec    integer,                                     -- null = whole-episode bookmark
  note        text,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  deleted_at  timestamptz,                                 -- soft delete (tombstone for sync)

  constraint bookmarks_episode_id_length check (char_length(episode_id) between 1 and 200),
  constraint bookmarks_time_sec_nonneg   check (time_sec is null or time_sec >= 0),
  constraint bookmarks_note_length       check (note is null or char_length(note) <= 10000)
);

comment on table public.bookmarks is
  'Private per-user bookmarks. Soft-deleted via deleted_at so deletions sync across devices.';

-- Sync cursor: "give me my rows changed since <last pull>".
create index if not exists bookmarks_user_id_updated_at_idx
  on public.bookmarks (user_id, updated_at);

-- updated_at is the sync cursor, so it must come from ONE clock: the server's.
-- It is therefore overwritten on insert as well as update; whatever the client
-- sends is ignored (a device with a skewed clock would otherwise write rows
-- that other devices never pull).
create or replace function public.set_updated_at()
returns trigger
language plpgsql
set search_path = ''
as $fn$
begin
  new.updated_at := now();
  return new;
end;
$fn$;

drop trigger if exists bookmarks_set_updated_at on public.bookmarks;
create trigger bookmarks_set_updated_at
  before insert or update on public.bookmarks
  for each row execute function public.set_updated_at();


-- -----------------------------------------------------------------------------
-- minute_comments (comments anchored to a timestamp of an episode)
-- -----------------------------------------------------------------------------
create table if not exists public.minute_comments (
  id          uuid primary key default gen_random_uuid(),
  -- FK to profiles (not auth.users) so PostgREST can embed
  -- profiles(username, avatar_url). profiles cascades from auth.users.
  user_id     uuid not null default auth.uid() references public.profiles (id) on delete cascade,
  episode_id  text not null,
  time_sec    integer not null check (time_sec >= 0),
  body        text not null check (char_length(body) between 1 and 2000),
  created_at  timestamptz not null default now(),

  constraint minute_comments_episode_id_length check (char_length(episode_id) between 1 and 200)
);

create index if not exists minute_comments_episode_id_time_sec_idx
  on public.minute_comments (episode_id, time_sec);
create index if not exists minute_comments_user_id_idx
  on public.minute_comments (user_id);


-- -----------------------------------------------------------------------------
-- questions (ask-for-next-episode + topic suggestions)
-- -----------------------------------------------------------------------------
create table if not exists public.questions (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid not null default auth.uid() references public.profiles (id) on delete cascade,
  kind          text not null check (kind in ('question', 'topic')),
  body          text not null check (char_length(body) between 3 and 1000),
  episode_id    text,
  -- Server-owned: moderators change it with the service role / dashboard.
  status        text not null default 'open'
                  check (status in ('open', 'planned', 'answered', 'archived')),
  -- Server-owned: maintained by the question_votes trigger below.
  upvote_count  integer not null default 0,
  created_at    timestamptz not null default now(),

  constraint questions_episode_id_length
    check (episode_id is null or char_length(episode_id) between 1 and 200)
);

create index if not exists questions_status_upvote_count_idx
  on public.questions (status, upvote_count desc);
create index if not exists questions_user_id_idx
  on public.questions (user_id);


-- -----------------------------------------------------------------------------
-- question_votes
-- -----------------------------------------------------------------------------
create table if not exists public.question_votes (
  question_id  uuid not null references public.questions (id) on delete cascade,
  user_id      uuid not null default auth.uid() references auth.users (id) on delete cascade,
  created_at   timestamptz not null default now(),
  primary key (question_id, user_id)
);

create index if not exists question_votes_user_id_idx
  on public.question_votes (user_id);

-- Keeps questions.upvote_count equal to the number of vote rows.
-- SECURITY DEFINER because clients have no UPDATE privilege on upvote_count.
-- It only ever touches the single question the vote row points at, by +/-1,
-- and takes no caller-controlled input beyond that (already RLS-checked) row.
-- The primary key guarantees one vote per user, so the count cannot be
-- inflated by repeated inserts. UPDATE on question_votes is not granted to
-- clients, so a vote can never be moved between questions.
create or replace function public.handle_question_vote()
returns trigger
language plpgsql
security definer
set search_path = ''
as $fn$
begin
  if tg_op = 'INSERT' then
    update public.questions
       set upvote_count = upvote_count + 1
     where id = new.question_id;
    return new;
  elsif tg_op = 'DELETE' then
    -- When the question itself is being deleted (cascade) this matches no row.
    update public.questions
       set upvote_count = greatest(upvote_count - 1, 0)
     where id = old.question_id;
    return old;
  end if;
  return null;
end;
$fn$;

drop trigger if exists question_votes_sync_count on public.question_votes;
create trigger question_votes_sync_count
  after insert or delete on public.question_votes
  for each row execute function public.handle_question_vote();


-- -----------------------------------------------------------------------------
-- Function privileges
-- Trigger functions are not meant to be called through the API. Triggers keep
-- firing regardless of EXECUTE (it is only checked when the trigger is created).
-- -----------------------------------------------------------------------------
revoke all on function public.handle_new_user()      from public, anon, authenticated;
revoke all on function public.set_updated_at()       from public, anon, authenticated;
revoke all on function public.handle_question_vote() from public, anon, authenticated;


-- -----------------------------------------------------------------------------
-- Table privileges
-- Start from zero (Supabase may or may not have granted ALL to anon and
-- authenticated by default, depending on the project's Data API settings),
-- then grant exactly what the app needs.
--
-- NOTE for client code: because INSERT/UPDATE are column-scoped, a request
-- that names any other column (e.g. sending created_at, status, or using
-- .upsert() on minute_comments/questions) is rejected with 42501
-- "permission denied". Use .insert() / .update() with the listed columns only.
-- -----------------------------------------------------------------------------
revoke all on table
  public.profiles,
  public.bookmarks,
  public.minute_comments,
  public.questions,
  public.question_votes
from public, anon, authenticated;

grant all on table
  public.profiles,
  public.bookmarks,
  public.minute_comments,
  public.questions,
  public.question_votes
to service_role;

-- profiles: world-readable; owner may edit display fields only.
grant select on table public.profiles to anon, authenticated;
grant update (username, avatar_url) on table public.profiles to authenticated;

-- bookmarks: private data, owner has full control of own rows (RLS below),
-- including upsert with client-side id / created_at / deleted_at.
grant select, insert, update, delete on table public.bookmarks to authenticated;

-- minute_comments: world-readable; author may edit the body or delete.
grant select on table public.minute_comments to anon, authenticated;
grant insert (id, user_id, episode_id, time_sec, body) on table public.minute_comments to authenticated;
grant update (body) on table public.minute_comments to authenticated;
grant delete on table public.minute_comments to authenticated;

-- questions: world-readable; author may edit content or delete.
-- status and upvote_count are deliberately absent from INSERT and UPDATE.
grant select on table public.questions to anon, authenticated;
grant insert (id, user_id, kind, body, episode_id) on table public.questions to authenticated;
grant update (kind, body, episode_id) on table public.questions to authenticated;
grant delete on table public.questions to authenticated;

-- question_votes: world-readable; a user adds / removes their own vote.
grant select on table public.question_votes to anon, authenticated;
grant insert (question_id, user_id) on table public.question_votes to authenticated;
grant delete on table public.question_votes to authenticated;


-- -----------------------------------------------------------------------------
-- Row level security
-- (select auth.uid()) instead of auth.uid(): evaluated once per statement
-- (initplan) rather than once per row.
-- -----------------------------------------------------------------------------
alter table public.profiles        enable row level security;
alter table public.bookmarks       enable row level security;
alter table public.minute_comments enable row level security;
alter table public.questions       enable row level security;
alter table public.question_votes  enable row level security;

-- profiles --------------------------------------------------------------------
drop policy if exists "profiles: read for everyone" on public.profiles;
create policy "profiles: read for everyone"
  on public.profiles for select
  to anon, authenticated
  using (true);

drop policy if exists "profiles: update own" on public.profiles;
create policy "profiles: update own"
  on public.profiles for update
  to authenticated
  using      (id = (select auth.uid()))
  with check (id = (select auth.uid()));
-- No insert policy (rows come from the auth trigger) and no delete policy
-- (rows go away when the auth user is deleted).

-- bookmarks -------------------------------------------------------------------
drop policy if exists "bookmarks: read own" on public.bookmarks;
create policy "bookmarks: read own"
  on public.bookmarks for select
  to authenticated
  using (user_id = (select auth.uid()));

drop policy if exists "bookmarks: insert own" on public.bookmarks;
create policy "bookmarks: insert own"
  on public.bookmarks for insert
  to authenticated
  with check (user_id = (select auth.uid()));

drop policy if exists "bookmarks: update own" on public.bookmarks;
create policy "bookmarks: update own"
  on public.bookmarks for update
  to authenticated
  using      (user_id = (select auth.uid()))
  with check (user_id = (select auth.uid()));

drop policy if exists "bookmarks: delete own" on public.bookmarks;
create policy "bookmarks: delete own"
  on public.bookmarks for delete
  to authenticated
  using (user_id = (select auth.uid()));

-- minute_comments -------------------------------------------------------------
drop policy if exists "minute_comments: read for everyone" on public.minute_comments;
create policy "minute_comments: read for everyone"
  on public.minute_comments for select
  to anon, authenticated
  using (true);

drop policy if exists "minute_comments: insert own" on public.minute_comments;
create policy "minute_comments: insert own"
  on public.minute_comments for insert
  to authenticated
  with check (user_id = (select auth.uid()));

drop policy if exists "minute_comments: update own" on public.minute_comments;
create policy "minute_comments: update own"
  on public.minute_comments for update
  to authenticated
  using      (user_id = (select auth.uid()))
  with check (user_id = (select auth.uid()));

drop policy if exists "minute_comments: delete own" on public.minute_comments;
create policy "minute_comments: delete own"
  on public.minute_comments for delete
  to authenticated
  using (user_id = (select auth.uid()));

-- questions -------------------------------------------------------------------
drop policy if exists "questions: read for everyone" on public.questions;
create policy "questions: read for everyone"
  on public.questions for select
  to anon, authenticated
  using (true);

drop policy if exists "questions: insert own" on public.questions;
create policy "questions: insert own"
  on public.questions for insert
  to authenticated
  with check (user_id = (select auth.uid()));

drop policy if exists "questions: update own" on public.questions;
create policy "questions: update own"
  on public.questions for update
  to authenticated
  using      (user_id = (select auth.uid()))
  with check (user_id = (select auth.uid()));

drop policy if exists "questions: delete own" on public.questions;
create policy "questions: delete own"
  on public.questions for delete
  to authenticated
  using (user_id = (select auth.uid()));

-- question_votes --------------------------------------------------------------
drop policy if exists "question_votes: read for everyone" on public.question_votes;
create policy "question_votes: read for everyone"
  on public.question_votes for select
  to anon, authenticated
  using (true);

drop policy if exists "question_votes: insert own" on public.question_votes;
create policy "question_votes: insert own"
  on public.question_votes for insert
  to authenticated
  with check (user_id = (select auth.uid()));

drop policy if exists "question_votes: delete own" on public.question_votes;
create policy "question_votes: delete own"
  on public.question_votes for delete
  to authenticated
  using (user_id = (select auth.uid()));


-- -----------------------------------------------------------------------------
-- Realtime
-- Postgres Changes respects the SELECT policies above. Guarded so the
-- migration can be re-run and also works where the publication is missing.
-- -----------------------------------------------------------------------------
do $do$
declare
  t text;
begin
  if not exists (select 1 from pg_catalog.pg_publication where pubname = 'supabase_realtime') then
    raise notice 'publication supabase_realtime not found, skipping realtime setup';
    return;
  end if;

  foreach t in array array['minute_comments', 'questions'] loop
    if not exists (
      select 1
        from pg_catalog.pg_publication_tables
       where pubname = 'supabase_realtime'
         and schemaname = 'public'
         and tablename = t
    ) then
      execute format('alter publication supabase_realtime add table public.%I', t);
    end if;
  end loop;
end;
$do$;
```
