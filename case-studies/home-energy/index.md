# Home energy forecaster, personal product: case study log

A running log of Peace's own home battery forecaster: a PWA that takes two numbers off a solar inverter and its battery (the load, and how many charge lights are on) and says when the battery will run out tonight and whether it lasts until the sun carries the house. Updated as deliverables land. Source material for the eventual portfolio case study.

---

## Engagement context

- **Client:** Peace Akinwale (own product, one household).
- **Stack:** React 19, TypeScript and Vite as an installable PWA, IndexedDB on the device, Supabase for sign-in and sync between a phone and a Mac, a static container on Railway.
- **Method:** a `decisions.md` with dated entries, failing tests committed before fixes, and live checks in a browser after each deploy.

---

## 2026-11-30, a red banner nobody could explain, an app that wouldn't update, and a three-model audit

Written the same day, from the project's git log (commits `559456d` to `06d1748`), its `decisions.md`, `design/audit-2026-11-30.md` and `design/verification.md`, Supabase edge logs read in the session, and checks run in the session.

### What shipped

- **The sync banner, root-caused.** The owner asked why the app "always shows retry". Every sync request in the server logs that evening had returned 200, so the failures never reached the server. Two causes:
  - One failed attempt, typically the first after the phone wakes, raised a red banner. That part is inferred, because a failed request leaves no server trace.
  - The banner could never say why. The client library reports errors as plain objects, and the code only read the message off `Error` instances.
  - The fix: quiet retries at 3 and 10 seconds, a banner only after three failures in a row, and the real reason in it.
- **Updates without reinstalling.** A browser looks for a new service worker when a page loads, and an installed app on a phone rarely reloads. The app now checks every 30 minutes and whenever it comes back to the front, and applies the update unless the owner is mid-entry. Proven live: a page left open moved itself from one build to the next with no manual reload. Settings now shows the build time so the owner can see it happen.
- **An independent audit.** Three reviewers on different models read the code without seeing the author's conclusions. Every finding was rerun before it was fixed, and each fix went in behind a failing test committed first.
  - 25 findings: 23 fixed, 2 left for the owner with reasons.
  - Tests went from 128 to 145 passing.

### Decisions worth recording

- **The owner's own answer outranks the model.** The audit's top finding was that "it ran out" in the morning question changed nothing: the main screen kept predicting a run-out hours away. A reported outage now becomes the new starting point on every screen, and the screen says "You reported…" instead of "by the app's sums".
- **One cautious simplification was left alone.** On cloudy days the run-out answer ignores weak sun that the chart counts, so it can read up to about an hour earlier than the chart. A fuzz run gave identical counts before and after the audit fixes, which proved it predates them. It is the model erring safe, so it went to the owner as a question rather than being changed unasked.

### Frictions and course corrections

- **The test that should have caught the banner bug couldn't.** It mocked the server error as an `Error` instance, which the real library never returns. The new tests mock the error in its real shape.
- **The author's own update guard nearly blocked every update.** The first version of the "is the owner mid-entry?" check matched any pressed button on the main screen, and one toggle there is always pressed. It was caught in review before shipping, narrowed, and then confirmed false on the live page at rest.
- **A boundary case had hidden from every hand test.** A 1-light reading gave an earliest run-out 72 hours away after any change in its first 5 minutes. The cause was that the simulation recorded "empty" only on a move into empty, so a case that started at 0% never registered. Fuzzing 20,000 cases took the out-of-order results from 594 to 0.
- **A redeploy shipped the identical bundle.** The host reused its build cache when no file had changed, so the second build needed for the update test had to come from a real change.

### Why this matters for the portfolio

- Every bug was traced to a mechanism with evidence before it was fixed: server logs for the banner, a live two-build test for updates, a before-and-after fuzz count for the model.
- The audit was set up so the reviewers could not simply agree with the author, and the report says which findings were proven, which were traced only in code, and which were left alone and why.

---
