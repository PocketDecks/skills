# Performance changes

Use when a change claims a mobile or frontend performance gain, or when measuring load, startup, interaction, reflow or contrast evidence

## Scope and authority

- Keep a performance change bounded. Third-party scheduling, authentication restructuring, catalogue redesign, framework migration and cache-header changes need separate approval
- A brief labelled for owner approval is not authorisation: acknowledge it, verify branch and head read-only, and wait for a direct instruction. Inspection and profiling explicitly permitted are already authorised
- Preserve asset classes. Hero art that should show a zoomed crop keeps the square deck thumbs (183 px), and full-card portrait thumbs belong in the deck grid below. Fix a cramped mobile frame by frame size or crop window, not by swapping the source
- A `sizes` value on a shared component is a contract for every consumer: separate primary and secondary hints, derive each from the rendered CSS size at the target viewport and DPR, and keep a conservative shared default that the motivating route overrides. `rem` inside an HTML `sizes` attribute resolves against the browser's initial font size, not the page root rule; use px that matches the layout arithmetic
- Lazy-load only the cards the mobile breakpoint hides, and keep desktop cards loading after a resize. Verify each width, DPR, route and fixed-size caller with a fresh browser context: a resized page can keep a decoded source and hide a wrong hint. Report CSS width, device-pixel need and the selected source width
- Desktop zoom checks use native browser zoom (a fresh profile, no device-metrics override), not emulation: at 50% zoom the CSS viewport doubles while DPR halves

## Measuring

- Hold source, generated data, serving method, compression, cache headers, browser version, throttling, region and consent state fixed between baseline and candidate. Interleave cold runs at least five times, report every sample, spread and median, and record encoded and decoded bytes separately
- Configure cache and storage before navigation, and install long-task observers with `evaluateOnNewDocument`. Validate from the data: cold runs show real transfer and primed runs zero. A static scratch server needs `Cache-Control`/ETag or no priming happens
- Measure a named action with real input to its observable result (attribute flip, `aria-expanded`, route change, rendered text). `element.click()` plus two animation frames reports before completion. Timing comes from one clock, and report how many real presses dispatched, not the retry loop's count
- A readiness collector tracks each dataset's current request state, not an append-only hash or error log: a retained hash from an earlier success must not mask a later failed or pending refetch, and a later success clears the failure. Bind the published digest to the same request-identity check after asynchronous hashing, and vary query strings in held-response overlap controls because Chrome coalesces same-URL fetches
- Read a supplied PageSpeed report from its embedded JSON and record each script's status and bytes before calling a workload first- or third-party-only: a failed request at status `-1` is not proof that consent suppressed it. A repeat claim needs observed cache reuse and every residual transfer explained. Treat timing differences inside sample spread as inside noise
- Contrast and axe dispositions must describe the paint that renders: computed font size and weight (which set the threshold), the foreground and background hex pair, the compositing layer and ancestor backgrounds. Compute WCAG ratios yourself in both themes from the real tokens, and keep jsdom out of the paint claim: it returns `var(--token)` unresolved, and only a four-component `rgba(...)` carries alpha
- A chart caption that states a count names the plotted point count (qualified as opponents with shared samples), not the table row count. A label that serves two measures needs two keys, and a guard that scans for a value must scope to the row that owns it
- Keep raw samples beside a superseded method, label them superseded and retract the conclusions the old method cannot support by name. A no-regression claim needs the corrected method run on both sides of the comparison
