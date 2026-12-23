# Browser checks, probes and placement matrix

Covers `scripts/preview-placement-check.mjs` (the Chromium matrix `yarn check:preview-placement`), local Puppeteer probes and headed verification. Rebuild `dist/` immediately before any browser evidence run, and never run two builds or two matrices at once: `yarn build:site` writes `dist/` in place and the prerender binds a fixed loopback port

## The placement matrix

- Rows live in the group whose function calls them; `--only <group>` filters groups by substring and skips the required-set diagnostics, so it is a diagnostic aid, never a gate. An unmatched `--only` selects no group, prints `0/0 checks passed` and exits 1. Add each new row id to `REQUIRED_CHECKS` in the same edit, or the run reports a `required-<id>` diagnostic
- Give each row id both viewport dimensions: a width-only key collides when two rows share a width and one overwrites the other in a count map
- Wrap each scenario group in its own try/catch that records a failing check, and catch the browser launch separately. A failed launch records no scenarios, so the run prints `0/0 checks passed` and exits 1; never read that summary as success. Fail when any required row is missing, skipped or duplicated
- Assert reachability before a press: `elementFromPoint` at the control's centre must return the control or a descendant. Use a real coordinate press (`page.mouse.click(x, y)` at the centre) for at least one open and one close per row; `el.click()` bypasses hit testing, so a cover over the control stays invisible
- Measure settled geometry: wait for the image or panel element rather than a fixed delay, and re-measure after it grows (a just-mounted or mid-load box grows after the write). A resize reflows the article and Chrome's scroll anchoring moves the trigger, so assert containment immediately after the resize, scroll the trigger back into view, then hit-test and press there. Compare positions measured in the same run; a hard-coded document coordinate fails an environment shift
- Measure line rhythm from the distinct line-box tops of text nodes (or `Range.getClientRects()` tops), not from per-element rect heights: an inline sibling can inflate a line box while the glyph rect stays at font size. Assert the paragraphs that carry an eye against paragraphs that do not
- An inline or inline-flex `min-height` re-pitches every line it sits in. Keep the 24 px touch target in an absolutely positioned `::after` and leave the inline box at glyph size
- Visibility checks walk the ancestor chain for `opacity`, `visibility` and `display`; contrast checks walk ancestors to composite each non-transparent background. Reading only the element's own style reports a hidden element as visible
- Match keyboard traversal structurally (`document.activeElement.nextElementSibling.dataset.testid === "card-preview-toggle"`), not by node identity: a re-render on open replaces the focused node
- A failed row is re-run on the base build before calling it a product defect: check out the base data (`git checkout <base> -- public/data public/og src/data src/app/last-updated.ts firebase.json`), rebuild, and run the same group. A row that fails only on submitted data is a probe assumption. Re-run a failing CI job once first: a second matching failure is deterministic
- Inject each negative control's fault alone. Two faults at once can mask each other, and a control that cannot reach its own fault is no proof

## Local probes and evidence

- Serve `dist/` on loopback yourself; the interactive browser harness refuses loopback URLs. Drive it with the repo's pinned Puppeteer from a script placed inside the worktree, because bare imports resolve from the script's directory (`/tmp` copies fail with `ERR_MODULE_NOT_FOUND`). Delete the script afterwards and keep screenshots and JSON outside the repository
- Register `page.evaluateOnNewDocument` before `goto` for observers, storage seeds, `navigator.language` and viewport options. An observer installed after `networkidle0` misses startup, and a seed after load is already too late
- A `page.select` or attribute read can succeed against prerendered markup before hydration. Require a side effect only the live app produces, or wait on a state marker the app owns
- Dismiss the consent banner with its own button and wait for it to disappear before probing: a fixed banner swallows `elementFromPoint` and clicks, and covers mid-viewport targets at short viewports. Dismiss it first in any keyboard walk, because the modal traps Tab
- Write each check's result into the JSON file as it runs, not only at the end. Build detail objects defensively so a null state records a fail rather than a crash. Give the state reader an explicit closed shape (`!state || state.panels === 0`) and verify the element at a tap point before tapping
- Headless Chromium reports `(hover: none)` and does not open a press-owned control on hover. Record hover checks as needing a headed run, not as passes. For hover behaviour that is under test, shim `matchMedia` via `evaluateOnNewDocument` and say so
- Label every result by where it ran: hosted preview at the head, scratch build, or a historical head. Keep page errors separate from third-party console noise, and assert on stable attributes the library guarantees rather than hashed classes

## Headed verification

- Drive headed Chromium (`headless: false`) when the task requires a headed pass, and assert per step: footer build stamp, headings, ready markers, panel geometry, and `document.documentElement.scrollWidth <= window.innerWidth` at 1440, 667 and 320. Throw on a failed assertion and screenshot each stage in both themes; a step that returns without throwing proves nothing
- The footer build stamp shows the merge commit a preview deployed, not the branch head. Resolve it once in `vite.config.mts` (`VITE_BUILD_SHA`, then `GITHUB_SHA`, then the short HEAD, else `dev`) and prove the stamp commit has the head among its parents before treating preview behaviour as evidence about that head
- Local prerender detachments (`Navigating frame was detached`), `EADDRINUSE` on port 4173 and browser-runner detachments in the placement check are local flakes. Kill your own leftover server, rebuild once, and let the hosted preview at the same head settle it; a hosted pass overrules local noise, and a local pass never overrules a hosted failure
