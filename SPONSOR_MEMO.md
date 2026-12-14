# Sponsor memo: Margins

**From:** Adwika Narain · **Date:** December 14, 2026 · [Live app](https://margins-editor.netlify.app/app/) · [Product Page](https://margins-editor.netlify.app/)

## Decision: pause

Margins works as a prototype. On the live site, authors add a draft, Margins builds a Glossary of the story, and they fix typos and contradictions in one click, with undo and version history. An outside tester used it without help. On my 10-manuscript quality test, the review improved from **35.5 to 39 out of 40**, and AI spend over the last 30 days was **$0.07**.

I'm pausing for two reasons. First, the AI isn't yet robust enough for the job writers would actually use it for: **a whole novel**. Second, I don't have the time right now to fine-tune it properly, or to develop the longer-term vision it belongs to. I plan to pick it back up when I do.

## Why pause

- **It can't read a full manuscript yet.** The AI reads the first ~60,000 characters of a draft, about 10,000 words, in each run. That's a setting in the code, and it applies to every account. A novel is 70,000–100,000 words. Checking chapter 30 against chapter 2 means splitting the book into parts and carrying the story's facts between them. That's a real rebuild, and none of it has been tested.
- **Subtle plot conflicts are the hardest part, and the least proven.** On my test set, the final review still missed 2 planted plot conflicts: a character who has died later appears alive, and a gun left at home is later drawn. It caught the simpler ones, like a changed eye colour, a name spelled two ways, or an age that doesn't add up. Plot conflicts are the main reason a writer would pay, and I haven't yet seen the AI catch them reliably on long text.
- **I don't have the time to do this well right now.** The next steps (full-length testing, an editor-labelled answer key, privacy guardrails) need steady time with real writers, not a rushed build.
- **Unpublished manuscripts need stronger guardrails first.** Writers are protective of unfinished work. Before real authors upload full books, Margins should only use AI providers that don't keep the text, and it needs a "delete my manuscript" button and verified email accounts. Today, accounts aren't email-verified and there's no delete option.

None of these is a dead end, which is why this is a pause, not a kill.

## When and how I'd restart

I'll restart when I have more time to fine-tune the product, and once these three things are in place:

1. **Full-length testing works:** Margins reviews whole manuscripts in parts, and the test set grows to full chapters, labelled by a professional fiction editor.
2. **It catches story conflicts reliably:** the review catches most planted plot conflicts on full-length chapters, using gpt-4.1-mini or a stronger model if the tests show it's worth the cost.
3. **The privacy guardrails are in place:** no-retention AI providers, manuscript deletion and email verification.

When it restarts, Margins is also the first step of a longer vision I want to develop properly: a **DIY publishing partner for emerging writers**. Editing comes first, followed by marketing and content strategy built from the same story knowledge, with writers keeping their rights.

## While paused

The live app stays up on free plans (Netlify, Supabase, PostHog), and the AI key stays capped at $2. Its monthly cost is about $0. One thing to know: Supabase pauses free projects after a week without activity, so it may need a wake-up before a demo.
