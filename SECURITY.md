# SECURITY.md · Margins security audit (Build 3)

**Live app:** https://building-with-ai-f26.github.io/margins/app/
**Security test page:** https://building-with-ai-f26.github.io/margins/app/security-test.html
**Audit date:** November 23, 2026 · **Updated:** December 4, 2026 (backup, dependency audit, agent review, save limit) · **Lane:** Beginner

Margins holds unpublished manuscripts, so the main question is simple: **can anyone other than the author see or change an author's work?** This file lists what I checked, what I found, what I fixed and what's still open.

## How Margins is put together now

| Part | Where it runs | What it can see |
| --- | --- | --- |
| App pages (HTML, CSS, JavaScript) | GitHub Pages (public) | Nothing secret. Holds only the Supabase *publishable* key and the PostHog project token, which are meant to be public |
| Sign-in (email + password) | Supabase Auth | Email addresses and hashed passwords |
| Saved work: drafts, Glossary, history, reports, working copy | Supabase Postgres, table `docs` | Locked per account by row-level security |
| AI requests | Supabase Edge Function `smart-task` → OpenRouter (`openai/gpt-4o-mini`) | The text being reviewed, only while the request runs |
| OpenRouter API key | Supabase secret `OPENROUTER_API_KEY` | Never in the browser or on GitHub |
| Third-party code in the browser | Served from the Margins site itself (`docs/app/vendor/`), pinned versions | supabase-js 2.120.0 (sign-in and database calls) and mammoth 1.13.0 (reads .docx uploads in the browser) |
| Analytics and session replay | PostHog | Page events; replays with manuscript text and all typed input masked |

The database setup is in [`supabase/schema.sql`](supabase/schema.sql) and the AI function is in [`supabase/functions/smart-task/index.ts`](supabase/functions/smart-task/index.ts).

## What I checked, found and fixed

| # | Checked | Found | Fixed? |
| --- | --- | --- | --- |
| 1 | **Who can open an author's work** | Build 2's sign-in was email-only with no password. Anyone who typed the same email on the same device could open that work. | ✅ Replaced with Supabase email + password sign-in. The session is held by Supabase, not by a typed email. |
| 2 | **Can one account read or change another's data?** | On the public site, work was saved only in the visitor's browser (`localStorage`), so it didn't follow the author and wasn't protected by a real account. | ✅ Moved to a Supabase table with row-level security (RLS). Policies for select, insert, update and delete all require `auth.uid() = user_id`. Proven by the second-account test below. |
| 3 | **Can a signed-out visitor read the table?** | The `anon` role gets table access by default in Supabase. | ✅ `revoke all on public.docs from anon`. Signed-out reads now fail with "permission denied". |
| 4 | **Is the AI key exposed?** | A key on a public page can be copied, which is why Build 2's public site had no AI. | ✅ The key lives only in Supabase secrets and is used inside the Edge Function. It isn't in the page, the repo or `.env.example`. `.env` is git-ignored. |
| 5 | **Can strangers run up the AI bill?** | An open AI endpoint could be called by anyone, any number of times. | ✅ The function requires a signed-in user (it calls `use_ai_call()` with the caller's token, and signed-out calls get 401). It enforces 30 requests per person per day, caps prompts at 90,000 characters, and only answers requests from the Margins site and localhost. The OpenRouter key also has a $2 spending cap. |
| 6 | **Can someone change their own usage count?** | If the usage table were writable, a user could reset their limit. | ✅ `ai_usage` has RLS on and no grants for `anon` or `authenticated`. Only the `security definer` function `use_ai_call()` changes it. |
| 7 | **Secrets in code** | Searched the repo for keys. Only the Supabase publishable key (`sb_publishable_…`) and the PostHog `phc_` token appear; both are public by design. No `service_role` or secret key anywhere. | ✅ Nothing to remove. |
| 8 | **Script injection (XSS)** | Manuscript text, Glossary entries and AI output are shown on the page. | ✅ Checked: all of it goes through the app's `esc()` function before display, and AI suggestions are dropped unless their quote is found in the author's own text. |
| 9 | **Session replay recording manuscripts** | PostHog session replay could capture unpublished text. | ✅ Replays mask every input (manuscript box, password) and the manuscript view, evidence quotes and fix previews (`maskTextSelector`). Emails aren't sent to PostHog. |
| 10 | **Local server (`server.py`)** | A file-saving API could be tricked into writing outside its folder. | ✅ Paths are checked against a strict pattern and `..` is blocked; data goes to the git-ignored `margins-data/` folder. Only used when running locally. |
| 11 | **Oversized saves** | Very large saves could fill the database. | ✅ The database rejects paths over 300 characters and items over about 500 KB. The app also stops drafts at about 40,000 words. |
| 12 | **One account filling the database** | Nothing stopped one account from saving thousands of items. On Supabase's free tier (500 MB) that could block every other author. | ✅ Per-account save limit (Dec 4): at most 3,000 saved items and 25 MB per account, enforced by a database trigger, so it can't be bypassed from the browser. See below. |
| 13 | **Third-party libraries** | supabase-js was loaded as a floating `@2` from a CDN, and mammoth was version 1.6.0, which has a known advisory. | ✅ Both upgraded, pinned and self-hosted (Dec 4). See the dependency audit below. |

## December 4 update

### 1. Database backup

- **What:** a full copy of the `docs` table (every account's drafts, Glossary, history, reports and working copy), exported on **December 4, 2026** from Supabase → Table Editor → `docs` → **Export → Export table as CSV**. The database structure, security rules and functions are in [`supabase/schema.sql`](supabase/schema.sql), so the CSV plus that file can rebuild the database.
- **Where it's kept:** privately, on my own computer. It contains authors' manuscripts, so it is **never** committed to GitHub or shared.
- **Why manual:** I don't rely on Supabase's built-in backups (point-in-time restore is a paid feature). A manual export before each risky change is the plan for now.
- **How to restore:** create the tables with `supabase/schema.sql`, then in Table Editor → `docs` → **Insert → Import data from CSV**.
- **Before each database change:** export again (AGENTS.md "Ask me first" already requires asking before any SQL that changes or deletes data).

### 2. Dependency audit: supabase-js and mammoth

Margins runs two third-party libraries in the browser. I audited both with `npm audit` (npm 10.9.9, Dec 4, 2026):

| Library | What it does in Margins | Before | Finding | Fix |
| --- | --- | --- | --- | --- |
| **@supabase/supabase-js** | Sign-in, saving to the database, calling the AI function | `cdn.jsdelivr.net/npm/@supabase/supabase-js@2`: a *floating* version from a CDN | No known vulnerabilities in 2.120.0. **Risk:** "@2" means any future release, or a compromised CDN, would run inside Margins with access to the signed-in session, without me changing anything. | Pinned to **2.120.0** and served from Margins' own site: `docs/app/vendor/supabase-js-2.120.0.js` (MIT licence). |
| **mammoth** | Reads `.docx` manuscripts in the browser | `cdnjs` **1.6.0** | **Moderate advisory GHSA-rmjr-87wv-gf87** (directory traversal, affects 0.3.25–1.10.0). Margins only uses it in the browser, where the risk is low, but the version was vulnerable. | Upgraded to **1.13.0** (`npm audit`: 0 vulnerabilities) and self-hosted: `docs/app/vendor/mammoth-1.13.0.browser.min.js` (BSD-2 licence). |

After the change, the live app, the security test page and the AI quality test page load no code from other sites except PostHog. Re-tested: sign-in page loads, a `.docx` upload is read correctly, both test pages load.
**To update later:** run `npm audit` on the pinned versions, then replace the files in `docs/app/vendor/` and the script tags.

### 3. Agent review

I asked my coding agent (Claude) to review the whole codebase as a security reviewer (`docs/app/*.js`, `*.html`, `supabase/schema.sql`, the `smart-task` function). It read every place where text reaches the page, every database call and every outside script.

| # | Finding | Severity | Result |
| --- | --- | --- | --- |
| R1 | mammoth 1.6.0 has a known advisory | Medium | ✅ Fixed (upgraded and self-hosted) |
| R2 | supabase-js loaded as a floating version from a CDN | Medium | ✅ Fixed (pinned and self-hosted) |
| R3 | No per-account limit on saved items or total size | Medium | ✅ Fixed (database trigger, below) |
| R4 | Script injection (XSS): manuscript, Glossary, AI suggestions, edit history, error messages and emails are all shown on the page | High if present | ✅ Checked: every one goes through `esc()` or `textContent`. No unescaped user or AI text found. |
| R5 | The AI function accepts requests with no `Origin` header (for example from a script, not a browser) | Low | Accepted: it still requires a signed-in user's token, counts against their 60-a-day limit, and only allows the two approved models. |
| R6 | "Recently used on this device" stores up to 5 emails in the browser, visible to the next person on a shared computer | Low | Left: see below |
| R7 | The Supabase session token is kept in the browser's storage (the Supabase default), so a successful script injection could read it | Low (R4 found no way in) | Left: see below |
| R8 | The test pages (`security-test.html`, `eval.html`) are public and can create accounts | Low | Accepted: they only create normal accounts, which have the same limits as everyone else. |

### 4. Per-account save limit

A database trigger (`docs_save_limit`, in `supabase/schema.sql`) runs before every save:

- **3,000 saved items** per account (drafts, reports, history and so on);
- **25 MB** in total per account (each item is also capped at about 500 KB).

Over the limit, the save is refused with a clear message ("Save limit reached: each Margins account can keep up to 3,000 saved items."), which the app shows to the author. Because it's in the database, it can't be skipped by changing the page. **Tested** on a copy of the table: item 3,001 was refused, updating an existing item still worked, and a second account was unaffected. Together with the 60-a-day AI limit, one account can no longer use up the free-tier database or the AI budget.

## December 7 update (Build 5: shipping)

- **Hosting:** the site now also runs on Netlify (`margins-editor.netlify.app`). The AI function's allowed origins were updated to add exactly that address; nothing else changed.
- **No secrets in Git history:** I scanned all 39 commits (`git log --all -p`) for OpenRouter, Anthropic, Supabase secret/service-role and JWT patterns. The only matches were the placeholder in `.env.example` and the two public-by-design keys (Supabase publishable key, PostHog token). `.env` was never committed.
- **No secrets in browser code:** the pages contain only the publishable key and the PostHog token; the OpenRouter key exists only as a Supabase secret.
- **Spending cap:** the OpenRouter key `margins_live` has a hard $2 credit limit (spend in the last 30 days: $0.07), on top of the 60-requests-a-day limit per account.
- **Logs and rollback:** deploy logs in Netlify, runtime logs in Supabase (Edge Functions → smart-task → Logs). Rolling back to the previous Netlify deploy took under 5 seconds.

## The proof: second-account test

The **security test page** (`docs/app/security-test.html`) runs against the live Supabase project:

1. **Account A** signs in and saves a private note.
2. A **signed-out visitor** tries to read everyone's work and to use the AI.
3. **Account B** signs in and tries to list all work, read A's note by A's user ID, overwrite it, edit it, delete it and read the AI usage table.
4. **Account A** signs back in and checks the note is unchanged.

Expected result: Account A's own checks show **PASS** and every other attempt shows **REFUSED ✓** (for example, *"new row violates row-level security policy"* and *"permission denied for table docs"*). The screenshot of this result is submitted with Build 3.

## What's left (known risks)

- **Email addresses aren't verified.** "Confirm email" is off because Supabase's built-in email sender allows only 2 emails an hour. Someone could sign up using an address they don't own. They still can't see anyone else's work, but it means no password-reset emails yet. *Next:* add a custom email sender (for example Resend) and turn confirmation back on.
- **No password reset.** It's tied to the item above. A forgotten password currently means a new account.
- **Leaked-password protection and MFA are off.** These are Supabase settings to consider before real authors use it.
- **Manuscripts go to a third-party AI.** Text sent for review passes through OpenRouter to OpenAI. The app should say this clearly before the first review, and authors with confidential work should know.
- **Glossary entries aren't masked in session replays.** Character names and facts can appear in replays. *Next:* mask the Glossary page too, or turn replay off on private pages.
- **No way to delete old items yet.** An author who reaches the save limit can't clear old reports from the app. *Next:* a "delete old reports" button.
- **Recently used emails (R6)** stay in the browser on shared computers. *Next:* a "Forget this device" button, or stop showing them.
- **Session token in browser storage (R7).** Normal for Supabase apps; the protection is keeping script injection out (R4) and loading no outside code except PostHog.
- **Backup restore not rehearsed.** The CSV export exists, but I haven't yet restored it into a test project.
- **No automated tests in CI.** The security test is run by hand. Build 4 adds tests.
- **The 30-a-day limit is per account.** Someone could create many accounts to get more AI requests. The OpenRouter spending cap limits the damage.
- **The demo ("See how it works") saves nothing and has no AI on the live site.** That's intentional, so nothing about the demo is stored.
