# Codex execution plan

Use this branch as the starting point. The existing root index.html is the NOIR ESSENCE portfolio concept; agency/index.html is a dependency-free workspace prototype. Keep the main branch unchanged until review.

## Sprint goal
Deliver small, tested, mobile-first prototypes, not six paid production services. No paid subscriptions, live transactions, automatic outreach, or fabricated client results.

1. **Storefront:** preserve the catalog/cart; add a clearly marked simulated checkout and optional user-supplied video with accessible playback controls. Document how a qualified account owner could later configure a sandbox payment provider, using server-side credentials and verified webhooks. Never request credentials in chat or commit secrets.
2. **Agency desk:** test prospect entry, stage updates, deletion, browser persistence and export; add transparent manual website-audit criteria and a reusable responsive site template. Do not scrape personal information or send messages.
3. **Advertising toolkit:** improve the brief generator with storyboard, original voiceover script, shot list, and asset checklist. Actual media generation requires a separate available model or user assets.
4. **Management assistant:** extend the local project tracker with milestones, estimated costs and status. No claims of AI functionality without an actual integration.
5. **Original Shorts toolkit:** generate editable original-script briefs, shot lists and caption drafts. No copying copyrighted videos, auto-upload, or earnings claims.
6. **Wan setup:** write an optional GPU notebook setup guide using the official model documentation; check licenses, hardware, runtime and free-tier limitations. Do not download huge weights or assume GPU availability. Label this blocked until a compatible runtime is verified.

## Acceptance criteria
- Mobile layout at 360 and 768 pixels; keyboard navigation, labels and readable contrast.
- Verify cart quantities and local data persistence. Test malformed stored data, empty forms, export and copy fallback.
- Use local or appropriately licensed assets; no secrets, real payment information or private customer data.
- Run available tests and document exact results. If no browser runner exists, report that limitation.
- Keep work isolated in a branch, open one reviewable pull request and summarize changed files, test results and outstanding blockers.
- Prioritize items 1–3 when time or resources are limited. Do not claim any unfinished items are complete.
