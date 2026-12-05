# Fanlight, personal product: case study log

A running log of Fanlight, Peace's own tool for AI search answers. A Chrome extension relays what ChatGPT, Claude and Perplexity already sent to her browser, and the app reports the fan-out searches and sources behind each answer. Updated as deliverables land. Source material for the eventual portfolio case study.

---

## Engagement context

- **Client:** Peace Akinwale (own product).
- **Stack:** Next.js app and a Chrome extension in one npm workspace, Postgres on Supabase, hosted on Railway at `fanlight.peaceakinwale.com`, Google sign-in only.
- **Repo:** `Peace-Akinwale/fanlight` (private), branch `main`.

---

## 2026-11-25, first production deploy, and deploys gated so a red build or a bad variable can't ship

Written the same day, from the session's commands, the repo's git log and CI runs, and Railway's deployment list. The app was built before this session. This was the day it went live, with a pasted step-by-step setup guide as the brief.

### What shipped

- Fanlight live at `https://fanlight.peaceakinwale.com`: health check 200, a Let's Encrypt certificate, and the login page handing off to Google with the right callback.
- Build, start and health-check commands set on the Railway service itself, plus the repo connection, the custom domain and DNS (a CNAME and a verification TXT record).
- PR #1, merged as `a947762`:
  - a startup config check that runs before migrations and names a bad variable in one log line without printing its value (7 unit tests)
  - CI now creates the test database it was missing and runs typecheck and build
  - Railway's "Wait for CI" turned on
- Proof the gate works: the merge commit sat WAITING on Railway until CI passed on `main`, then deployed. CI on the two commits before it had failed.

### Decisions worth recording

- **Rejected one step of the brief.** The guide said to delete the main site's `*.peaceakinwale.com` domain to free the subdomain. That wildcard also serves `www` and another live app, and the hosting plan allows only two custom domains per service, so it couldn't be split up. Instead: remove it, add the new domain, and re-add it straight away.
- **Secrets stayed in Peace's hands.** Asked to paste a database password and API keys into the host, the agent declined and wrote small scripts instead. Peace ran them. They read the clipboard, test the database login first, and set the values without printing them.
- **"Never fail again" reframed honestly.** Peace asked that deploys never fail again. No one can promise that. What shipped instead: a failing commit can't deploy, a bad variable fails with a plain message, and a failed deploy leaves the live version running.
- **Checked before resetting a shared password.** The database is shared with two other apps. Before Peace reset the main database password, every service on the host was checked for which database user it logs in as. Only Fanlight used that one.

### Frictions and course corrections

- **Re-adding the wildcard changed its target.** The main site's `www` and one sub-app failed their certificate check for a few minutes until DNS was repointed. Sign-in to the DNS registrar had to wait on Peace.
- **The first deploy failed.** The pasted database URL still held the provider's `[YOUR-PASSWORD]` placeholder. The app crash-looped through 11 health checks over 5 minutes. An earlier clipboard check had looked for the placeholder text but not for brackets around it, so it missed this.
- **Red CI still deployed.** Another agent's commit went live with failing tests, because nothing tied deploys to CI yet.

### Why this matters for the portfolio

- A setup guide is a hypothesis. The one step that would have broken two live sites was caught by checking what depended on it before acting.
- Hardening means gates you can watch working, not a promise: a deploy held in WAITING, a config error in plain words, and the last good version still serving.

---

## 2026-11-25, one personal brand across Google sign-in, with permission review kept separate

Written from the same day's Google-verification handoff and deployed source commits. This continued the production setup above. The public policy pages and app endpoints were checked again while recording this entry; earlier browser sign-in evidence is identified as such.

### What shipped

- Public app, privacy and terms pages on peaceakinwale.com, deployed in portfolio commit `0885413`. All returned HTTP 200 in the closing check.
- Peace Akinwale branding verified and published for the shared Google project. Earlier fresh sign-ins reached the existing Fanlight, MyLinks and Read Aloud accounts.
- ContentDB's Google button moved onto its own domain, retaining the existing accounts and access rules. The rollout's fresh sign-in passed; its separate brand appeal remained under review.
- MyLinks' reconnect message no longer invents a weekly expiry or says its production Google app is in testing.

### Decisions worth recording

- **Brand verification is not permission verification.** Basic sign-in and sensitive document access have different review requirements. The docs explicitly keep the unfinished scope application open.
- **Preserve the intended write feature.** A proposed reduction to read-only document access was withdrawn when Peace clarified that Draft Scorer will add new content in a new document tab. That feature must work before it appears in the review demo.
- **Parked means parked.** Garde's broken sign-in was investigated, then left alone when Peace confirmed the product is parked.

### Frictions and course corrections

- Google's automated ContentDB check rejected the public homepage, so an appeal was submitted rather than calling the brand approved.
- ContentDB's first build failed in its existing font downloader. Bundling the same fonts locally removed that build dependency.
- Secret rotation remains a separate follow-up. No claim is made here that the replacement has passed a new sign-in or that the old secret has been retired.

### Why this matters for the portfolio

- Shipping authentication includes the consent screen, domain ownership, account continuity and clear review status. A working login is evidence for that login, not proof that every requested Google permission is approved.

---

## 2026-11-25, a separate sending key for Fanlight, with delivery verification left open

Written from the same day's Resend account check, Fanlight decisions and Railway deployment metadata. Invite sends had returned a domain-verification error even though the domain was verified in Peace's personal Resend account.

### What shipped

- Peace replaced Fanlight's reused email key with a dedicated key. The prepared configuration uses Sending access, restricted to peaceakinwale.com.
- The latest Fanlight deployment, commit `fe184f4`, reported success. Its homepage and health endpoint returned HTTP 200 in the closing check.

### Decisions worth recording

- **Separate the products' sending keys.** Fanlight's credential belongs with its verified domain and can be managed without changing the portfolio's or Read Aloud's key.
- **Keep new credentials private.** The agent prepared the form, then handed control to Peace before creation and entry. No replacement key appeared in agent output.

### Frictions and course corrections

- Domain verification was already complete, so no DNS change was needed. A key from another account or team was suspected; that diagnosis was not independently established.
- Deployment health is confirmed. A test invite arriving and the interactive Members list still need verification, so the email issue is not recorded as fixed.

### Why this matters for the portfolio

- Check the account and deployed credential context before changing working DNS. Record deployment health and actual email delivery as separate results.

---

## 2026-11-26, capture on five assistants proven on recordings, an honest review, and an extension with no key

Written the same day, from the Fanlight repo's merged pull requests, its decision log, the test findings and the session's own runs. The day began as a request to move the database, test the extension on three client accounts and try the site check. It became a rebuild of how answers are captured, after the first live test showed most assistants were not captured properly.

### What shipped

- **Faster pages by moving the app, not the database.** The app and one sibling service moved to the hosting region beside the database. Query time on the health check fell from 89 to 18 ms.
- **Pull request 3: capture any prompt, on five assistants.**
  - No questions typed in first: the prompt as typed becomes the question.
  - Every reader was checked against hundreds of recorded sessions before use: ChatGPT, Claude, Perplexity and Google AI Mode 30 of 30 answers each, Gemini 47 of 47.
  - Each source now keeps its snippet, its rank in the assistant's own results, publish date, which search found it, the sentence it was cited for, and timings.
  - A live side panel fills in while the answer is written, and the toolbar icon pulses while a capture records.
- **Pull request 4: no connection key.** The extension works from the normal Fanlight sign-in. On the live site a capture saved with no key, and the open Runs page showed it 10 seconds after the prompt, without a reload.
- **Pull request 5:** the client picker names the client on the page, and the sidebar no longer squashes on a short window.
- **Checks:** 152 tests, a type check and a name check passed before the last merge, and CI passed on `main` at `141f1c2`.

### Decisions worth recording

- **Moved the app to the database, not the database to the app.** Peace's brief said move the database. Checking where the other services lived showed the cheaper fix ran the other way, and Peace chose it.
- **Stopped building to research.** Midway, Peace said the work was going too fast on too few facts. Building paused. The rebuild followed a written plan based on 1,802 recorded sessions, and Peace approved it before coding resumed.
- **Not every answer searches.** A run with zero searches is checked against its own stream before it is called a bug. One Claude answer showed zero searches, and its stream confirmed it never searched.
- **No key, with a guard.** Removing the key meant the browser's sign-in had to be enough. The app accepts that sign-in only from the extension or from itself. That stops other sites, including sibling subdomains that browsers treat as the same site. Old keys keep working until removed.

### Frictions and course corrections

- **A confident number was wrong.** The Gemini reader was reported as "47 of 47 recordings, 1,508 sources". A review found each recording held three prompts. The reader returned an earlier prompt's answer in 41 of them, and the 1,508 was merged and double-counted. The corrected reader gives the newest answer in 47 of 47 and 354 pages. The test harness was fixed to pass the prompt the way a live capture does.
- **Two absence claims were wrong.** "Claude sends no searches" and "Gemini shows sources only after a click" were both disproved by the recordings and reverted.
- **The review found 15 bugs before merge.** Three independent review passes found runs filed under the wrong question, old answers saved as new, and captures lost silently. All were fixed before the merge, and the pull request was held as a draft until then.
- **Gemini withdraws answers.** In the live test Gemini wrote a full answer, then replaced it with a refusal. Fanlight had saved the withdrawn answer. It now saves what the page ended up showing and counts the refusal as blocked.
- **Two assistants still lack a clean live run.** Gemini refuses scripted prompts and Perplexity's free plan hit its search limit. Both readers are proven on recordings only.

### Why this matters for the portfolio

- A reader that "works on 47 of 47 files" can still be wrong if each file holds three units. The proof has to check the right unit, called the way production calls it.
- Publishing the corrections is part of the work. The review that overturned a reported number happened before merge, and the pull request said so.

---

## 2026-11-27, a redesign thrown out for losing what worked, and a written spec another agent built seven batches from in one evening

Written the same day, from the session's notes, the spec file, the Fanlight repo's pull request list and its decision log. The brief was to improve how Fanlight looks and reads. The day's own work was a review and a spec. The build that followed was done by a separate agent session working from that spec, and is credited as such below.

### What shipped

- **A page-by-page review with Peace** of the live app and of a wireframe of every screen, recorded as he went: what to keep, what to change and why.
- **A spec of about 4,650 words:** 12 decisions, each page in turn, nine questions still open, and the work split into eight batches with one pull request each.
- **A handoff prompt** naming the files to read, in order, and the rules to work by. Peace gave it to an agent of his choosing.
- **A colour comparison** of five screens in the current look and a proposed light one, shown side by side at the same size.
- **What the spec led to, built by another agent session the same day:** eight pull requests (6 to 13) merged between 16:10 and 19:50 Lagos time, covering the first seven batches. The eighth batch was still in progress when this was written. Those pull requests are that session's work. This entry claims the review and the spec.

### Decisions worth recording

- **Keep the colours.** The first wireframe was grey. Peace called it worse and bland, so it was rebuilt in the current navy and gold. A light palette was then offered with measured contrast, and he declined that too. The lesson recorded in the spec: change the structure, keep what already works.
- **Not every wireframe page won.** Peace preferred the wireframe for Sources and the live app for Runs and Actions. The spec takes each page on its own evidence, not the redesign as a package.
- **Every diagram is on the page when it opens.** Drawing fan-out diagrams as the reader scrolls was proposed for speed. Peace refused: the reader should only scroll. The spec says to fix speed some other way if it is slow, and never to hide a diagram.
- **Advice needs quotes from both sides.** The goal is to never recommend something a client already did. So each recommendation must carry an exact quote from the client's page and from the page an assistant cited, code checks each quote appears in the fetched text, and "could not tell" stays a valid answer.
- **Paid steps need a yes first.** A crawling service and the model that reads pages were both written into the spec as needing an estimate and Peace's approval, with the estimates kept out of the app.

### Frictions and course corrections

- **The first redesign removed things Peace liked.** It dropped the per-assistant cards and the colour that told sources apart. It was thrown out and redone.
- **An instruction was read as a comment.** Peace wrote "a question (use prompts)". The first reply treated it as an aside. It was a naming decision, later confirmed and built.
- **A proposal was unclear.** The first explanation of how to show repeat answers did not land. A worked example did, and it became a toggle between the latest capture and all versions.
- **The spec's code notes went stale within hours.** They describe the app before the build. The spec now carries a status line saying so, and the handoff lists which open questions the build answered.
- **Not verified by this session:** the merged work was not re-tested here, and the live app was not opened after the merges. The cost figures in the spec are estimates from token counts, not measurements.

### Why this matters for the portfolio

- A redesign is judged by what it keeps as much as by what it adds. Showing the old and new side by side, per page, let the owner keep the good parts of both.
- A spec that states decisions, open questions and rules plainly can be handed to a different agent and built from the same day.

---

## 2026-11-28, capture controls and grouped evidence shipped, with live saving still unresolved

Written from merged pull requests, retained reproductions, release records and the same day's live-provider checks. Merge revisions were checked again for this entry. The saved test results were not rerun for the log, and they do not establish client readiness.

### What shipped

- The project-local `verify-fanlight` workflow creates an isolated database and app, exercises client journeys, checks recovery and restore, and retains evidence after cleanup. Its records distinguish fixture, real-provider and production checks.
- [PR #19](https://github.com/Peace-Akinwale/fanlight/pull/19), merged as `58b875b`, fixed a reproduced control race: clicking Record while the previous Pause request was still saving could silently lose the Record action. The regression retains both the failing sequence and the corrected result.
- The same release groups sources into expandable website rows, with cited links first and the original URLs and metadata preserved. Repeated links no longer overwhelm the panel's initial view.
- [PR #20](https://github.com/Peace-Akinwale/fanlight/pull/20), merged as `fadc79e`, changes the start action to a play triangle. Pause bars and hover labels make the single control's next action explicit.

### Decisions worth recording

- **Restore the main app's design.** Peace rejected the broader colour and spacing changes. The app returned to its established navy and gold; the separately approved off-white side panel stayed.
- **Recording is deliberate.** Signing into the dashboard connects the panel, but does not start recording every ordinary AI conversation. The user controls capture with one play/pause button.
- **Preserve evidence behind a quieter view.** Grouping sources changes how people find links, without deleting repeated URLs or turning uncited returned pages into citations.

### Frictions and course corrections

- Live saving remained unresolved after the control fix was released. Fresh provider answers completed, but did not appear as saved captures in the isolated app. A metadata-only server trace showed successful state polling and no capture upload request during the observed window.
- The prepared extension and the version actually loaded in everyday Chrome could not be independently matched. The installed version check remains pending; this is an unresolved diagnostic dependency, not a proven cause.
- A suspected Claude selector change was dropped after the full message wrappers showed the existing selectors were still present. No speculative parser patch was shipped.

### Why this matters for the portfolio

- A working control, a passing fixture and a deployed release are different from a customer's answer being saved. Keep that distinction visible, even when it prevents a readiness claim.
- Reduce the initial information load by organizing evidence and making controls understandable, while preserving the owner's accepted design.

---

## 2026-11-25, one personal brand across Google sign-in, with permission review kept separate

Written from the same day's Google-verification handoff and deployed source commits. This continued the production setup above. The public policy pages and app endpoints were checked again while recording this entry; earlier browser sign-in evidence is identified as such.

### What shipped

- Public app, privacy and terms pages on peaceakinwale.com, deployed in portfolio commit `0885413`. All returned HTTP 200 in the closing check.
- Peace Akinwale branding verified and published for the shared Google project. Earlier fresh sign-ins reached the existing Fanlight, MyLinks and Read Aloud accounts.
- ContentDB's Google button moved onto its own domain, retaining the existing accounts and access rules. The rollout's fresh sign-in passed; its separate brand appeal remained under review.
- MyLinks' reconnect message no longer invents a weekly expiry or says its production Google app is in testing.

### Decisions worth recording

- **Brand verification is not permission verification.** Basic sign-in and sensitive document access have different review requirements. The docs explicitly keep the unfinished scope application open.
- **Preserve the intended write feature.** A proposed reduction to read-only document access was withdrawn when Peace clarified that Draft Scorer will add new content in a new document tab. That feature must work before it appears in the review demo.
- **Parked means parked.** Garde's broken sign-in was investigated, then left alone when Peace confirmed the product is parked.

### Frictions and course corrections

- Google's automated ContentDB check rejected the public homepage, so an appeal was submitted rather than calling the brand approved.
- ContentDB's first build failed in its existing font downloader. Bundling the same fonts locally removed that build dependency.
- Secret rotation remains a separate follow-up. No claim is made here that the replacement has passed a new sign-in or that the old secret has been retired.

### Why this matters for the portfolio

- Shipping authentication includes the consent screen, domain ownership, account continuity and clear review status. A working login is evidence for that login, not proof that every requested Google permission is approved.

---

## 2026-11-25, a separate sending key for Fanlight, with delivery verification left open

Written from the same day's Resend account check, Fanlight decisions and Railway deployment metadata. Invite sends had returned a domain-verification error even though the domain was verified in Peace's personal Resend account.

### What shipped

- Peace replaced Fanlight's reused email key with a dedicated key. The prepared configuration uses Sending access, restricted to peaceakinwale.com.
- The latest Fanlight deployment, commit `fe184f4`, reported success. Its homepage and health endpoint returned HTTP 200 in the closing check.

### Decisions worth recording

- **Separate the products' sending keys.** Fanlight's credential belongs with its verified domain and can be managed without changing the portfolio's or Read Aloud's key.
- **Keep new credentials private.** The agent prepared the form, then handed control to Peace before creation and entry. No replacement key appeared in agent output.

### Frictions and course corrections

- Domain verification was already complete, so no DNS change was needed. A key from another account or team was suspected; that diagnosis was not independently established.
- Deployment health is confirmed. A test invite arriving and the interactive Members list still need verification, so the email issue is not recorded as fixed.

### Why this matters for the portfolio

- Check the account and deployed credential context before changing working DNS. Record deployment health and actual email delivery as separate results.

---


## 2026-11-30 to 2026-12-01, capture made trustworthy, a live check that found what tests missed, and paid API runs reconciled against the bill

Written from the `fanlight-trust` branch history, `decisions.md`, `docs/fanlight-trust-report.md` and the session's verification evidence. All of this sits on local `main` at `18b05c4`, 137 commits ahead of GitHub. None of it is pushed or deployed yet.

### What shipped

- Six capture defects (B1 to B6) each got a browser test that failed on the old extension before the fix and passed after. They cover tabs opened before install, two installed copies saving every answer twice, a new chat stopping capture, AI Mode follow-ups, silent drops, and version confusion. The panel now says "Why didn't this save?" with the stage, from a local trace.
- Every run records which model answered, and how Fanlight knows. Mention order is stored with each answer, backed by migration 0016 with a down path. The backfill on the seeded example data filled 503 positions across 410 runs, and a second run changed nothing.
- The app and side panel were rebuilt structure first, from Peace's redesign kit. Overview has a number strip, one table row per assistant and setup, and Change in points. Each prompt has its own page with trend, timeline and a two-run word diff. Every page was screenshotted at 1440 and 390, light and dark. Each stays within five coloured marks above the fold, and the client is the only accent.
- A live check found a bug no test had caught. Gemini answers never saved because gemini.google.com enforces Trusted Types, and the page reader re-parsed answer HTML as a string. The fix passes the element instead. A browser test that serves the same security header failed before the fix and passed after, and a real Gemini answer then saved with all five competitors ranked.
- A site's "are you human" check no longer loses an answer. The run waits in amber and saves when the answer finally appears (extension 0.2.12).
- API runs go through DataForSEO for ChatGPT, Claude, Gemini, Perplexity and Google AI Mode. They are stored as their own setup, never blended with browser captures, and every batch shows an estimate and needs a confirm. Migration 0017.
- Final gate on `573d438`: 543 of 543 unit tests, and 59 browser walks with 0 failed.

### Decisions worth recording

- **No CAPTCHA solving or bot evasion, even when asked.** The person clears a site's check and Fanlight keeps waiting. Running prompts without a person goes through APIs.
- **DataForSEO for every API run** (Peace's choice), with the Priority queue for the two scraper endpoints. Normal priority was half the price, but its 45-minute ceiling would outlast Fanlight's 15-minute wait and make manual collection routine.
- **An unknown cost is recorded as unknown, never as $0.** A dropped paid call is shown as "may have been charged".
- **The headline numbers combine setups, and say so.** The report's old "never blended" sentence contradicted the redesigned number strip, so the wording changed rather than the strip.

### Frictions and course corrections

- The first paid run (5 prompts across 5 assistants) saved 23 of 25 answers. Fanlight recorded $0.3061, but the account balance fell by $0.3141. The $0.008 gap was two scraper tasks whose connection dropped at exactly 60 seconds and were still billed. A held 90-second reply saved normally inside Fanlight's own server, which places the cut outside the app. The fix moved those endpoints to a queue that returns the task id and cost the moment a task is posted.
- Several verification runs failed for harness reasons, not product ones: a test still assuming the old price, a reused run folder the controller refused to overwrite, and a fake server loaded from the wrong path. That last one sent one refused, free request to the real API. A guard now stops the check unless the fake server is local.
- Still unproven: Claude, Perplexity and AI Mode in a signed-in browser, which bot checks blocked in the automated test, and the queue path on the real service.

### Why this matters for the portfolio

- Tests prove what they model. The Gemini bug and the 60-second billing gap only appeared against the real sites and the real invoice, so a live check and a balance reconciliation were treated as part of done, not an extra.

---

## 2026-12-02, paid API verification exposed misleading outcomes and citation counts

This continues the previous entry's local-only state. The API result repairs are now merged in Fanlight PR 28 at `0f1e4409dbe036e83876283ea9eaf5b984e67508`. The release was verified in the production interface, and its health endpoint was checked again while writing this entry.

### What shipped

- API progress distinguishes a provider returning no answer from an answer failing to save, and preserves the reported charge beside the outcome.
- Perplexity's ordered reference list is interpreted using the answer's actual numeric citation markers. Unused references remain retrieved sources. Reference positions are retained before duplicate URLs are merged, and source snippets and dates survive that merge.
- Google AI Mode's provider highlight markers no longer appear in displayed answers. Existing captured records remain unchanged; interpretation is shared by Runs, answer detail and Sources.
- API progress stacks its fields on narrow screens so the outcome remains within the viewport.

### Decisions worth recording

- **Repair interpretation without rewriting evidence.** Preserve the original capture and frozen reports; invalidate derived views and interpret old records only when their reference positions can be recovered reliably.
- **A provider's empty response is a separate outcome.** The Gemini tasks were accepted and charged but ultimately returned no answer. Their error and cost records are retained; the interface no longer calls this a failed save.

### Frictions and course corrections

- A browser assertion that an element was visible passed while the status was off-screen on a phone. Screenshot inspection revealed the problem; the regression now also checks that the outcome is in the viewport.
- Source deduplication could erase citation positions, and a later merge could discard source metadata. Both mechanisms were reproduced and fixed before the final release.
- The provider dashboard confirms Gemini moved from queued to no-results, but exposes no underlying cause. Gemini API readiness remains unresolved. No paid retry or support message was made after Peace declined further investigation.

### Why this matters for the portfolio

- A working API connection does not establish correct measurement. Inspecting real saved answers, their source links, provider receipts and the actual mobile layout caught failures that success labels alone concealed.

---

## 2026-12-03 to 2026-12-04, taking capture over from another agent, and a silent "did not search" traced to a Google format change

Written on 2026-12-04 at the end of the session, from the repo's `decisions.md`, the merge commits of PRs 31 to 33, and the session's own verification runs. Peace moved Fanlight's capture work from Codex to Claude Code and started a live CRM study on production the same days, so each fix had to land between her pilot captures.

### What shipped

- Three PRs merged and deployed at Peace's word: #31 (`b854609`), #32 (`7a49c72`), #33 (`ba33ecd`). Extension updated in place five times (0.2.21 to 0.2.25) in two Chrome profiles, each with a backup of the code it replaced, so neither profile lost its saved data.
- Google AI Mode sources: Google began writing its hidden data records with an extra key field. In a live response, 0 of 218 records parsed; with the field read, 83 parsed and all 7 citation chips resolved. A second guard now keeps the page's own source links when the network reply reads as "did not search", so the next format change shows up as a note, not a false zero.
- A model reads which brands each saved answer names (switched on in production with a $1 daily cap), and the side panel shows those names within seconds of a save, so competitors nobody set up still appear.
- A bug hunt over another agent's 77-commit UI polish, which found and fixed a site-health check that reported the client as blocking AI crawlers by reading other sites' robots.txt.
- Verification on each PR's head: CI green, and the local browser suite at 78 passed, 27 skipped, the same as `main`.

### Decisions worth recording

- **Grouping product names is the model's job, not string matching.** "Zoho CRM" sits inside "Bigin by Zoho CRM" and they are different products. So the reader now returns which product each name refers to, checked against the answer's own words, and the panel shows one row per product with the other wordings under it.
- **Publications are listed apart from brands.** PCMag and Forbes Advisor are cited, not recommended, so they get their own list and never count toward a brand's share.
- **Source cards with no page address are kept at their site, marked as such.** Dropping them undercounted sources; inventing an address would have been worse. The panel says the address was not given.
- **Another agent's undocumented reversals were not silently undone.** Six logged decisions that the UI polish reversed (theme, UTC labels, amber states, phone tables, two panel rows) were written down with a recommendation for each and left for Peace to confirm.

### Frictions and course corrections

- **The first fix for missing names was not a code fix.** The panel showed no brands because the name reader was off in production by an earlier decision. Switching it on needed Peace's go-ahead and a cost estimate (5 to 6 cents for the study).
- **A test that loaded Google with the prompt in the URL ran in Peace's signed-in browser** and added a history entry. Google tests moved to a separate signed-out browser.
- **A PR failed CI on a 5 second wait** for a save that takes about 4 seconds under load. The wait was widened; it was a test timing fault, not a product one.

### Why this matters for the portfolio

- A capture tool's worst failure is a confident zero. The fix was not only to read the new format but to make the same class of break visible the next time.
- Taking over from another agent meant checking its work against the project's written decisions, not trusting the merge.

---

## 2026-12-05, two live-pilot failures traced to their mechanism and fixed, each proved against recorded answers before release

Written the same day, from the Fanlight repo's git log and `decisions.md`, the private session handoff, the verification runs, and the replay scripts' outputs. Fanlight was being readied for Peace's CRM study: a real client tracked across Google AI Mode and ChatGPT. Each live pilot was checked by hand, and anything that saved wrong was fixed before the study could scale.

### What shipped

- **PR 39, app only (`8c4c26d`).** Google offered "Freelancer & Small Business CRM (Notion template)". The study client is called "Small Business CRM", so the run page counted the client as mentioned first and highlighted it.
  - The client's name inside another product's longer name no longer counts, once that answer's name reading has finished.
  - This applies on every surface that decides "mentioned": run page, runs list and filter, prompts, overview, client list, the side panel and the MCP tools.
- **PR 40, extension 0.2.32 (`4c3b555`).** A signed-out ChatGPT answer ended with a four-question questionnaire drawn as radio buttons. Fanlight saved the questions and none of the 23 options.
  - ChatGPT sends rich answers as a small UI program plus its own plain-text fallback. The fallback drops the options, and Fanlight saved the fallback.
  - The reader now reads the program as text, never running it, and puts each list of options back under its question.
- **Released and installed.** Both were released through CI, Railway and the published extension package. The package was installed in both Chrome profiles and checked file by file (14 of 14).
- **Confirmed live.** A fresh ChatGPT pilot (run irxRFgsS) then saved all 22 visible options of its own questionnaire.

### Decisions worth recording

- **Proved each rule against what was already recorded, not only against new tests.**
  - The questionnaire fix was replayed over 752 recorded ChatGPT sessions (1,516 answers). 114 answers changed, and every change was only added option lines.
  - The name rule was replayed over every name and sub-phrase in the saved readings (181 names), and each name it removed was explained.
- **Narrowed a rule after review rather than shipping it wide.** The first identity rule would also have hidden real mentions, "Dynamics 365" inside "Microsoft Dynamics 365" and "Bigin" inside "Zoho Bigin". A review caught this before merge. The rule now hides a name only in specific shapes (for example "Freelancer & X"), with tests for the cases that must still count.
- **Left out what the page does not show.** Dropdown options (hidden until opened) and controls built from page data at run time are not saved. A complete-looking answer that adds invisible text would be wrong in a different way.
- **Model labels left alone on purpose.** Google's picker showed a label Fanlight does not record. That was reviewed and logged as a possible feature for Peace to decide, not patched as a bug.

### Frictions and course corrections

- **The first full check of PR 39 ran against an old build.** The verification script launches whatever was built last; it does not build. Everything was rerun on a fresh build.
- **The questionnaire fix needed three passes.**
  - The first version handled only the shape in the failing run.
  - An audit across the recordings found two more shapes, and a wrong label picked from punctuation.
  - A review then showed that a substring check could silently skip a list whenever a short option like "Free" appeared in prose. It was tightened to whole lines, and the corpus confirmed no list had been lost.
- **One browser test failed once during release.** A client-switch navigation missed its 5 second window. That test file was rerun in a fresh environment and all 17 tests passed. It is recorded as a timing flake, not hidden.
- **The installed build and the published package differed by build ids only.** Peace's rule is that the installed copy must be the published build, so the exact production ZIP was installed and verified instead of the local build.
- **Still open when the day paused.** The name reader skipped "WhatsApp" written inside a questionnaire option, and quotes show markdown backslashes. Neither is diagnosed yet.

### Why this matters for the portfolio

- A capture tool's job is to save what the user saw. Both failures were found by comparing the saved run with the live page line by line, then traced to the exact mechanism (a provider's lossy fallback, a whole-word match with no notion of product identity).
- Every rule change was measured on hundreds of recorded answers before release, with the outcomes counted. "It passes my test" was never the bar.

---
