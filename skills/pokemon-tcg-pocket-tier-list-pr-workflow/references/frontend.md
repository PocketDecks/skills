# Frontend

`docs/reference/frontend-architecture.md` maps the providers, routes, query keys, contexts and pure helpers. `docs/explanation/ads-premium-and-consent.md` explains the ads, premium and consent layers. This file holds the contracts and traps that reviews keep returning to

## The deck page contract

- `/deck/:deckId` resolves its deck through `useDeckDetail` and `resolveDeckDetail` in `src/app/deck-resolution.ts`, by id from the raw pipeline data, filtered only by the missing-card rule. Never filter it by rank, paired trim, energy, EX, expansion or deck count, because any of those can drop a deck the visitor has already opened, and a fallback to a second build then renders a stale best list
- Cutting a card works like the tier list: missing counts change, the deck re-resolves, the best list swaps, and the grid, stats and alternatives move together. Do not reimplement cut visuals by hiding or dimming tiles
- When cuts leave no affordable list, the page stays up with the empty-state notice and a working Undo (`DeckEmptyState`). Only an unknown slug shows "Deck not found". Judge extinction with the missing-card rule on the deck's own lists, never by the deck's absence from the filtered tier list, which other filters also shrink
- Patching one exit condition of a ranked, filtered or trimmed collection used as an identity lookup leaves the bug class open, because any other way out of that collection reopens it. Look the deck up by id instead
- In a dispute about what `main` does, run both trees and read `git diff origin/main...HEAD`; that beats any written account, including handoffs
- Prove changes here with the real-data sweep `src/pages/deck/__tests__/DeckDetailPage.real-data-cut.test.tsx`

## Shared modules

- Each concept has one home. Deck display names live in `src/app/deck-display.ts`, card reference parsing in `src/app/card-ref.ts` (`parseDeckListRef` for `"2:a1-004"` refs), the deck slug in `scripts/deck-slug.mjs` with a re-export in `src/app/deck-slug.ts`, and one-swap diff logic in `src/app/deck-diff.ts`. Do not recreate local copies or split reference strings at call sites
- Code that a build script and the client share lives in `scripts/<name>.mjs`, imports nothing heavy (no `fs`, no Puppeteer), and comes with `scripts/<name>.d.mts` and a one-line re-export in `src/app/<name>.ts`, as `locale-route.ts` and `deck-head-copy.ts` do. Scripts load it with `require()`, which works for ESM without top-level await. Grep the built chunks for a toolchain string to prove nothing heavy reached the bundle
- `tsconfig.node.json` includes only `vite.config.mts` and `scripts/**/*.d.mts`, so the declaration file is what the typecheck sees
- The re-exports name their members, so a helper added to the `.mjs` stays invisible to `src/` until it is listed. The symptom is a typecheck error, `has no exported member '<name>'`
- Never import a prerender script from `src/` (Puppeteer would enter the browser bundle), never ship a `.cjs` file that `src/` imports (Vite's dev server does not convert it), and never add `"type": "module"` to the root `package.json`, which would break the CommonJS `scripts/*.js`. The Vite config is `vite.config.mts` for the same reason

## Data loading

- Keep required and optional queries in separate lifecycles. An optional fetch (meta share, analytics, enrichment) never joins the `Promise.all` that resolves required deck data, because a promise that never settles bypasses the rejection fallback and leaves the page loading. The regression test resolves the required response, leaves the optional one pending, and asserts the primary content renders without the optional field
- Meta share loads through `DecksProvider` and degrades to `null` on any failure. Do not fetch `/data/meta-share.json` anywhere else, and render missing optional data as an absent section, never an error page
- A frontend change that reads a new pipeline field cannot pass its gates until the committed data carries the field. Regenerate the data first, or let one change own both ends

## Shared UI shells

- `src/components/TierGrid.tsx` lays out the S to F tiers for the tier-list, cards and expansion pages: `items === null` shows `loadingLabel`, `[]` shows `emptyLabel`, and optional `filters` and `footer` slots carry page controls. Render every state through one page wrapper with a single conditional filter slot; an early return with a second copy of the shell is how an empty state drops the caller's filters. Keep `footer` inside the populated branch
- Test the shell in loading and empty states with its filters present, and test one real caller recovering after its filter changes. A grid-only test passes while a caller stays stranded on an empty result
- The deck page's `KeyStats` is a three-column grid and each `KeyStatRow` uses `display: contents`, with every cell pinned to its column so a row without a tooltip cannot shift the rows below. Keep the grid on the container, since per-row grids cannot share column widths. Pin cells with child selectors; interpolating sibling styled-components reads as use-before-declaration and fails the typecheck
- The open tooltip bubble (`src/components/Tooltip.tsx`) is `position: fixed` and clamped inside the viewport margins, with its accessible label from the translated `ariaLabel` prop. Do not return to icon-anchored absolute positioning, which overflows narrow screens whenever the icon sits near an edge
- The deck card's name label (`NameTip` in `src/components/DeckCard.tsx`) follows the same model. It is `position: fixed`, centred on the tile, clamped to the viewport margins and placed above the tile. It closes on any document scroll, caught in the capture phase, and follows the tile on resize, because a fixed label otherwise stays put while the page moves. Test a tile near the top, a lower tile and scroll dismissal
- Bundled UI images go in `src/assets/`, where Vite fingerprints them; `public/` is for files that need a stable URL. Resize art to its display size before committing

## Premium

- The premium windows (`10d` and `all`) and full movement data are enforced by delivery. They are not in `public/data/`, the refresh uploads them to Firestore, and security rules allow reads only for an active entitlement. Nothing in the interface is blurred
- New premium content follows the same path. Keep it out of the public files, load it through `src/app/premium-data.ts`, and cover the rule with `yarn test:rules`. A client-side gate over data the browser already holds is presentation, not enforcement; check with `curl` on the live URLs before claiming otherwise

## Consent and theme colours

- Consent overrides live in `src/consent/consent-overrides.css`. `ConsentProvider` renders no consent UI during prerender (`isPrerender` in `src/app/prerender.ts`); keep that guard
- The consent library reads separate light and dark variables. Under the `c15t-dark` class it reads `--button-primary-dark`, which the overrides set to `var(--f)`. Inspect both paths before changing a token
- For colour evidence, mount the real visibility gate and walk the flow to the dialog before asserting banner or dialog colours. A decorative pseudo-element covering a fill is not colour evidence. The first render must not look pressed or focused; keep `:focus-visible` and intentional `:active` styles
- Classify every consumer of a token (background, text, border, icon, chart, overlay, third-party setting) before changing it. When one token serves status colours and links, add a semantic link token instead of moving the shared one, and use an on-accent text token on accent fills rather than borrowing the page background as ink
- Probe rendered colours in a browser in both themes after confirming the active `data-theme` and `color-scheme`. Parse final values, composite alpha over the real background and compare contrast ratios for text on accent fills, chart ticks, tooltips and focus rings separately
- For prerendered pages, wait for route readiness, then clear transient runtime theme state immediately before serialising, and test that event order
- When a review asks for a resolved colour, do not weaken the test to a token string because jsdom cannot resolve it. Add the smallest runtime probe that fails when the rendered colour is wrong

## Missing-card persistence and acquisition

- Collection marks persist to localStorage under `pd-missing-v1` and undo history under `pd-missing-history-v1`. Persist both keys as one unit: read the previous pair first and restore both if either write fails, or a reload gives undo a stale batch. Clear BOTH keys in `beforeEach` of every test that mounts the provider
- `canUndo` is true whenever marks exist, even with unusable history: undo with an empty history removes the whole current batch as one action. Missing, corrupt or inconsistent history all take that marks-only path (an inconsistent batch pops without touching marks). A versioned key without a recovery path strands real visitor data behind a disabled button. The marks-only recovery stores no replacement batch
- A storage-failure test that stubs `setItem` must forward successful operations to the real storage and assert the intermediate write and the revert; a stub returning `undefined` for every key passes with the restoration branch deleted. Guard storage reads the same way: a denied getter throws on access and an unguarded read unmounts the hydrated client. Both loads sit in try blocks and degrade to in-memory persistence
- Swap affordability is `2 - marks >= required` per card, the same required/available model as `isAffordable`; a sum of marks per id labels an affordable swap as missing. Marks are per printing id and global across the site, not per deck
- Acquisition amounts (pack points, trade cost) come from the generated subset `src/content/acquisition.min.json` (`p`, `pp`, `tc`), built by `scripts/generate-acquisition.mjs` from the installed collection export, never from the core export. Load it lazily only when marks exist and prove an unmarked deck makes zero requests; unknown ids show an explicit no-data label, and every amount sits beside its translated label
- Keep the privacy paragraph's wording aligned with the actual browser persistence: local storage on the device surviving a reload, nothing sent anywhere, and the existing clearing controls. Assert storage and clearing phrases per locale and reject the old memory-only wording

## Windows, account scope and error surfaces

- Scope every private read by account tier: `decksKey`, `matchupsKey`, `cardScoresKey` and `trendsKey` use the supporter scope prefix only for premium windows (10d or all), while `metaShareKey(window, "full")` is supporter-scoped in every window and the trimmed tier is shared in public windows. `AuthContext` and `AccessEnded` call `removeQueries({ queryKey: supporterScopeKey })` on sign-out and UID change, and React Query can still return cached data while `enabled` is false
- Key scoping alone is not enough: gate rendered rows on `windowAllowedForAccount(account, window)` so a warm cache or a late response fetched for the previous account renders nothing while the next entitlement resolves
- Keep `WindowToggleBar` mounted in the loading, error and empty deck states: `DeckRoute` renders it above the skeleton, `DeckLoadError` renders it above its error message, and `DeckDetailPage` and `DeckFinderPage` render it in their error and empty branches. A state without the bar leaves a stalled load with no way to switch window; test the real error page (`DeckLoadError.test.tsx`), not a mocked child
- Error surfaces name the window and the section: a failed hub file shows the card breakdown unavailable line with its window label, not the generic live-stats line; keep shared error strings section-neutral. When shortening a shared error string, grep the test tree for the old text first
- Tier tiles show no game count: `DeckCard` has no games badge, and its accessible name is the deck name, the meta-share label and the guide label. Keep the sample count out of the tile and out of the accessible name; `DeckCard.test.tsx` pins that absence

## Premium loaders

- Keep SDK imports lazy. A `vi.mock` of an external package does not reach a dynamic `import()` inside the production module; route that import through a thin local module that statically re-exports the SDK, and keep the production import dynamic so module-load tests still see no SDK read until a load starts
- Key a shared refresh by the stale version plus a published-version counter held in the QueryClient and advanced whenever a published version is accepted. Do not key on `dataUpdatedAt` (millisecond collisions). A changed-version refresh advances the counter; a same-version refresh leaves it unchanged and drops its entry so the next load rechecks the manifest
- A delayed caller can replay a cached refresh after another load advanced the version: read the current cached version immediately after the shared refresh resolves and use it for the artefact retry, while still sharing the one in-flight request. A no-progress refresh leaves the version cache and counter untouched

## Consent v3 upgrade

- The v3 stack is `c15t` and `@c15t/react` at matching versions plus `@c15t/integrations` (replacing `@c15t/scripts`), with `gtag` imported from `@c15t/integrations/google-tag`; `@c15t/translations` keeps its own version
- Policy packs become `src/consent/policy-rules.mjs` (`policyRulePresets`, `PolicyRule[]`); `consent.categories` and `consent.scopeMode` move to the top level of each rule; `resolvePolicyRules({ rules, countryCode, regionCode })` replaces `OfflineClient(...).init(...)`. Keep `worldOptOutNoPrompt()` so the no-banner default and `ConsentDialogLink` survive, add `match.regionFallbacks` where a known country without a region would fall to the European opt-in rule, and keep `privacySignals.gpc.denyCategories`
- Provider: `ConsentProvider as C15tProvider` with `mode: local({ policyRules, acknowledgeNoRecords: true })`, `styles: false`, the bundled `@c15t/react/styles.css` after `layers.css`, and `ConsentTheme` inside the provider. `useConsent("marketing")` replaces `useConsentManager().has("marketing")`. The banner renders as a `region` in the provider tree; add `[data-testid="consent-banner-root"]` to `OPEN_MODAL_SELECTOR` in `popup-focus.ts`
- Add an upgrade test with a current `Date.now()` timestamp and the exact material policy fingerprint of the retired v2 pack: a valid v2 cookie triggers a fresh choice (both marketing and measurement false, no non-default Google Tag `consent` command published, banner shown, a fresh `save("all")` grants both). A modified v3 rule computes `policy-changed:<hash>` and fails closed
- A compact v2 cookie string parses as `legacy-v2` only when its material fingerprint matches; do not claim silent choice carryover without proving the match. Assert Japanese copy through the rendered provider rather than a key in `@c15t/translations/all`
- An assertion limited to the initial denied `consent` default does not prove a stored v2 grant stays inactive: v3 honours a valid v2 grant whose fingerprint matches and can publish an `update` command before any fresh choice. Probe `useConsent` and every non-default `consent` command

## Share cards, charts and image fallbacks

- Canvas cannot read CSS variables: resolve theme tokens to hex through the theme tokens before painting. A blob preview needs `blob:` in both `img-src` and `connect-src`, and the CSP from `firebase.json` must be tested on the served production build
- QR preload `<img>` elements rendered by `qrcode.react` carry no alt attribute; set `alt=""` on both hosts through a callback-ref effect, since reading `ref.current` during render captures null on first mount. Test with a mock that emits the img without alt
- Recharts does not pass centre or radius into a custom graphical child in this version; draw reference geometry as a measured overlay that observes the chart frame (`ResizeObserver`, guarded for jsdom) and derives radius from one helper. Captions that state a count name the plotted point count, not table rows; keep both hint keys in step in every locale
- Fit an export to the worst legal input before fixing its height: count rows, title lines and the QR block, wrap titles word by word, fall back from a failed thumbnail to the full image and then an explicit placeholder, and version export state by build so a stale completion cannot restore. Read the saved PNG, not canvas coordinates
- A failed generated thumbnail falls back to the remote card image, which must reproduce the crop (`DECK_THUMB_CROP` from `scripts/deck-thumbs.mjs`) through a transform and `data-fallback="true"`, or the tile shows the pale text box. Generate thumbs for the union of ids across every window artefact and the deck archive, lowercased
- Vendor brand marks ship from the vendor's official asset page with its official viewBox and fill, kept in theme tokens; pin the viewBox and a path fragment in a component test and verify computed fill and overflow in a real browser. Never redraw or recolour a mark
