# Decision Log

> ADR-style. Agents append new entries to **Archive — Full ADR History** below. Never
> edit past entries — supersede them with a new one.
>
> The **Standing Rules** section is a curated subset of cross-cutting rules every agent
> applies on every item. Promotion into Standing Rules is a deliberate user/manager call
> — agents do not promote rules from a normal spec/implementation cycle.
>
> **What belongs here**: project-level design and tech choices that affect how future
> agents write code across the codebase — stack choices, CSS conventions, API patterns,
> cross-cutting rules. **What does NOT belong here**: per-item pipeline decisions (e.g.
> "this item uses the visual-only track", "test-writer skipped for this item"). Those
> go in the item card's `## Notes` or `wiki/progress.md`.

## Format (Archive entries)

```
## D<n>: <title>
- **Date**: <YYYY-MM-DD>
- **By**: <agent or user>
- **Context**: <what prompted the decision>
- **Decision**: <what was decided>
- **Consequences**: <trade-offs, follow-ups>
- **Supersedes**: <D<n> or "none">
```

---

## Standing Rules

Cross-cutting rules every agent applies on every item. Promotion here is a deliberate user/manager call.

| ADR | Rule |
|-----|------|
| [D1](#d1-tests-are-storybook-play-functions-only) | Tests = Storybook play functions only. No `.test.ts`. |
| [D2](#d2-stack-and-architecture-choices) | Stack: SvelteKit + Svelte 5 runes + CSS custom-property tokens. No Tailwind. SSR-compatible. |
| [D3](#d3-fonts-self-hosted-via-fontsource-not-google-cdn) | Fonts via Fontsource npm packages. No Google CDN. |
| [D4](#d4-chakra-style-composable-components--strict-typescript) | Polymorphic `as` prop + `...rest` forwarding + strict TS. No `any`, no `@ts-ignore`. |
| [D5](#d5-no-global-utility-classes--css-scoped-to-components) | CSS scoped to components. `app.css` = fonts + tokens + base elements only. |
| [D38](#d38-primitives-first--always-use-design-system-primitives-in-higher-order-components) | Primitives first. Higher-order components must use design system primitives. |
| [D42](#d42-no-play-fn-assertions-for-visual-only-changes) | No play-fn assertions for visual-only changes. Test-writer is skipped on visual tracks. |
| [D43](#d43-text-or-snippet-slots-use-a-single-prop-string--snippet) | Text-or-snippet slots: single `prop?: string \| Snippet`. No parallel `*Content` props. |
| [D45](#d45-native-css-nesting-required----global-blocks-and-all-component-style-blocks) | Use native CSS nesting in all `<style>` blocks. Flat `.host :global(child)` selectors are banned. |

---

## Archive — Full ADR History

Append-only. Newest at the bottom. Never edit past entries — supersede with a new one. New ADRs go here by default.

## D1: Tests are Storybook play functions only
- **Date**: 2026-05-15
- **By**: bootstrap (user clarification)
- **Context**: User specified Storybook-based testing. User clarified: no separate
  `.test.ts` files; use CSF format stories with `play` functions; run via
  `@storybook/addon-vitest`.
- **Decision**: Every component's test harness is its `.stories.ts` file. Play functions
  use `@testing-library/svelte` + `@storybook/test` assertions. `@storybook/addon-vitest`
  runs them in Vitest browser mode (`npm test`). `@storybook/addon-a11y` audits
  accessibility in every Story.
- **Consequences**: No `*.test.ts` files anywhere. `test-writer` agent writes Stories
  with play functions; `implementer` makes them pass. Red state = play function
  assertion fails or a11y violation. Stories double as documentation.
- **Supersedes**: none

## D3: Fonts self-hosted via Fontsource, not Google CDN
- **Date**: 2026-05-15
- **By**: user
- **Context**: Design bundle referenced Google Fonts CDN for Inter Tight and JetBrains
  Mono. User preference is to avoid external CDN requests.
- **Decision**: Load both fonts via Fontsource npm packages (`@fontsource/inter-tight`,
  `@fontsource/jetbrains-mono`). Import in `src/app.css` (or `+layout.svelte`).
  The local `fonts/JetBrainsMono-Bold.ttf` from the design bundle is superseded by
  the Fontsource package.
- **Consequences**: No Google Fonts `<link>` in `<head>`. Font files are bundled with
  the app. Fontsource packages must be added as dependencies in B1 scaffold.
- **Supersedes**: none

## D4: Chakra-style composable components + strict TypeScript
- **Date**: 2026-05-15
- **By**: user
- **Context**: User wants components to be composable in the spirit of Chakra UI —
  compound sub-components, polymorphic `as` prop, full HTML attribute forwarding.
  Also: strict TypeScript (`noImplicitAny`, no `any` anywhere).
- **Decision**:
  1. **Compound components** — complex components export named sub-components as
     properties of the parent (e.g. `Card.Header`, `Card.Body`, `Card.Footer`).
     Implemented via named Svelte component exports from the category `index.ts`.
  2. **Polymorphic `as` prop** — interactive elements (Button, Card, etc.) accept
     an `as` prop (default `"button"` / `"div"`) and render via `<svelte:element
     this={as}>`, so `<Button as="a" href="...">` renders a semantically correct anchor.
  3. **HTML attribute forwarding** — every component destructures `...rest` from
     `$props()` and spreads it onto the root element, so all native HTML attributes
     work without explicit declaration.
  4. **Strict TypeScript** — `tsconfig.json` sets `strict: true`. Props are typed
     against the relevant `HTMLElementAttributes` type (e.g. `ButtonProps extends
     HTMLButtonAttributes`). No `any`, no `@ts-ignore`. Polymorphic props use a
     generic or union type to keep the `as` prop and its attribute set consistent.
  5. **Clean HTML** — minimal nesting, semantic elements, no wrapper divs unless
     structurally necessary. Class lists are computed, not concatenated strings.
- **Consequences**: Components are slightly more complex to author (generic types,
  `svelte:element`) but much more flexible to consume. The `as` prop requires care
  with ARIA roles when the element type changes. Stories must cover polymorphic usage.
  `@ts-ignore` is banned; if TypeScript fights, fix the types.
- **Supersedes**: none

## D5: No global utility classes — CSS scoped to components
- **Date**: 2026-05-15
- **By**: user
- **Context**: B3 produced `layout.stories.svelte` containing raw HTML with utility
  class strings (`.stack`, `.grid`, etc.) imported globally via `app.css`. User
  rejected this: "we are building a component library."
- **Decision**:
  1. `layout.css` and `patterns.css` are **removed from `app.css`**. Those class
     definitions are not a public API.
  2. CSS that drives a component lives in that component's `<style>` block —
     scoped by Svelte's compiler, no global leakage.
  3. Components expose **style props** (Chakra-UI style) rather than class strings:
     `<Stack gap="lg">` not `<div class="stack stack-lg">`.
  4. Build order is **bottom-up**: atoms (Button, Led, TagPill) → layout primitives
     (Stack, Inline, Grid, Container, Rule) → composites (Card, Nav, etc.).
     Each layer may only import from layers below it.
  5. Stories import and render the **component**, never raw HTML with utility classes.
     One `.stories.svelte` file per component.
- **Consequences**: More component files, but the exported API is clean, typed, and
  tree-shakeable. The raw CSS in `layout.css`/`patterns.css` becomes the
  implementation source that implementers read when writing component `<style>` blocks.
  `app.css` only retains fonts, token custom properties, and base element styles
  (things that must be global).
- **Supersedes**: none

## D2: Stack and architecture choices
- **Date**: 2026-05-15
- **By**: bootstrap (user interview)
- **Context**: Bootstrapping a personal Svelte component library implementing the
  Dexterlabs design system (claude.ai/design export).
- **Decision**: SvelteKit + TypeScript, Svelte 5 runes API, CSS custom properties for
  tokens (no Tailwind), Storybook 8 (`@storybook/svelte-vite`) for visual dev. No
  external UI primitive libraries. SSR-compatible, WCAG 2.1 AA.
- **Consequences**: Components must never use browser globals in render paths. All
  component props must be typed. Token changes are CSS-only. Cannot lean on Bits UI /
  Radix for accessibility — must implement ARIA patterns manually.
- **Supersedes**: none

## D6: B3 layout spec rewritten as Svelte component spec (supersedes CSS-only approach)
- **Date**: 2026-05-16
- **By**: spec-writer
- **Context**: The original `wiki/specs/B3-layout-helpers.md` specified CSS utility
  classes imported globally — the approach later rejected by D5. B3 is in-progress and
  required a clean spec aligned with D5 before test-writer and implementer could proceed.
- **Decision**: A new spec `wiki/specs/B3-layout-components.md` replaces the layout
  helpers spec as the implementation contract for B3. It specifies six Svelte 5
  components (`Stack`, `Inline`, `Spread`, `Grid`, `Container`, `Rule`) with style props,
  scoped CSS, and full `...rest` forwarding. The old `B3-layout-helpers.md` is retained
  in the wiki for reference but is marked superseded in `INDEX.md`.
- **Consequences**: `test-writer` writes stories against the component API. The global
  utility class tests in `B3-layout-helpers.md` are not built (they were for a rejected
  approach). Rail layout, split, and card-grid patterns are deferred — they are either
  composable via `Grid` or belong in later items.
- **Supersedes**: B3-layout-helpers.md (that spec covers a CSS-only approach rejected by D5)

## D7: SSR-safe palette persistence via $effect + browser guard
- **Date**: 2026-05-16
- **By**: spec-writer
- **Context**: The `Nav` component must read and write `localStorage` (key
  `'dxlb-palette'`) and set `data-palette` on `document.documentElement`. These are
  browser-only APIs. The component must also SSR without errors.
- **Decision**: All `localStorage` and `document` access is placed inside:
  1. `$effect(() => { if (browser) { ... } })` — fires only after hydration in the
     browser; never runs on the server.
  2. Event handler functions — which are only invoked by user interaction in the browser.
  The initial `palette` state is `'phosphor'` (dark default), so the server-rendered
  HTML always reflects the dark theme. A brief flash on first load for Paper-preference
  users is a known trade-off; a `<head>` inline script mitigation is a SvelteKit layout
  concern out of scope for this component.
  The `browser` import comes from `$app/environment` (available in SvelteKit projects).
- **Consequences**: No `ReferenceError` during SSR. The component is portable to
  Storybook (which runs in a browser anyway). The `localStorage` key `'dxlb-palette'`
  is the shared contract between `Nav` and any future palette-aware components — it must
  not change without updating all consumers.
- **Supersedes**: none

## D9: Composition stories split into separate files to preserve `component:` in primary story file
- **Date**: 2026-05-16
- **By**: spec-writer (B12)
- **Context**: The `stories-guide.md` requires `component:` in `defineMeta` so that
  Storybook auto-generates a prop table. But when a story renders multiple instances of
  the same component (e.g. "Multiple Pills", "Paired With Text"), adding `component:`
  causes a double-render: the CSF adaptor wraps the slot with the component AND the
  slot itself contains another instance.
- **Decision**: Stories that render multiple component instances are moved to a sibling
  `<Name>.composition.stories.svelte` file with no `component:` in its `defineMeta`.
  The primary `<Name>.stories.svelte` retains `component:` and covers all single-instance
  stories. This applies to `Led` ("Paired With Text") and `TagPill` ("Multiple Pills").
  `Rule.stories.svelte` omits `component:` entirely because both of its stories are
  composition-style.
- **Consequences**: Two new files are created (`Led.composition.stories.svelte`,
  `TagPill.composition.stories.svelte`). Play function counts and coverage are unchanged.
  The autodocs prop table is available for every primary story file.
- **Supersedes**: none

## D10: Select is fully custom; native `<select>` not wrapped
- **Date**: 2026-05-16
- **By**: spec-writer (B7)
- **Context**: The design system reference (`15-components-forms.html`) uses a bespoke
  dropdown (`.dxl-select` / `.dxl-trigger` / `.dxl-panel`) rather than a styled native
  `<select>`. The native element cannot be fully styled cross-browser (arrow icon,
  option colours).
- **Decision**: `Select` in B7 is a fully custom component built with a `<button>`
  trigger and a `<ul role="listbox">` panel, replacing the native element entirely.
  The component is controlled: the consumer manages selected value state and receives
  changes via an `onchange` callback. Full ARIA Listbox keyboard navigation (arrow keys,
  Home/End) is deferred to a later item; B7 delivers open/close via click and Escape,
  plus the required ARIA attributes (`aria-haspopup`, `aria-expanded`, `role="listbox"`,
  `role="option"`, `aria-selected`).
- **Consequences**: `label[for]` does not programmatically associate with the trigger
  `<button>` (documented in OQ-2 of B7 spec). The a11y addon may flag incomplete
  keyboard navigation (OQ-3). Both are known and non-blocking for B7.
- **Supersedes**: none

## D11: Field does not inject ARIA attributes into child controls via context
- **Date**: 2026-05-16
- **By**: spec-writer (B7)
- **Context**: `Field` wires label to control via `label[for]` + `input[id]`. It also
  needs `aria-invalid` and `aria-describedby` on the wrapped control. Svelte does not
  support slot prop injection that reaches into a child component's root element. Options
  are: (a) Svelte context (child reads context and applies attrs itself), (b) consumer
  responsibility, (c) Field renders the control directly (coupling).
- **Decision**: In B7, ARIA attribute application is the consumer's responsibility.
  The convention is documented in the Field spec: the consumer passes `id={inputId}`,
  `aria-describedby="{inputId}-hint"`, and `aria-invalid={!!error}` directly on the
  wrapped control. This keeps `Field` as a pure layout/label wrapper with no coupling
  to the control type. A future item may introduce a Svelte context approach for ergonomics.
- **Consequences**: More verbose usage at the call site. Storybook stories must manually
  set `aria-describedby` and `aria-invalid` on the inner control. This is a known
  trade-off for B7.
- **Supersedes**: none

## D12: Modal uses native `<dialog>` element with `showModal()`
- **Date**: 2026-05-16
- **By**: spec-writer (B8)
- **Context**: R7 specifies a backdrop overlay and SSR-safe mount. Options are: (a) a
  `<div role="dialog" aria-modal="true">` with a sibling backdrop div and manual focus
  trap, or (b) the native `<dialog>` element opened via `showModal()`.
- **Decision**: Use the native `<dialog>` element opened via `dialogElement.showModal()`
  inside `$effect`. This provides: built-in focus trapping, native Escape key handling
  (`cancel` event), native `::backdrop` pseudo-element, correct `role="dialog"` semantics
  without manual ARIA, and automatic focus restoration on close. The HTML `open` attribute
  is NOT used (that attribute creates a non-modal, non-trapped dialog without backdrop);
  only `showModal()` is used. `close()` is called to close. All `showModal()` / `close()`
  calls live inside `$effect` (SSR-safe: `$effect` runs only in the browser).
- **Consequences**: The component requires a `bind:this` reference to the `<dialog>` DOM
  element. The `::backdrop` pseudo-element cannot inherit CSS custom properties in most
  browsers (the backdrop colour is hardcoded as `rgba(7, 9, 8, 0.85)`). Storybook renders
  in a browser context, so `showModal()` is available in all test environments. No custom
  focus-trap JavaScript is needed.
- **Supersedes**: none

## D13: Modal CSS uses `.modal[open]` selector for flex layout to avoid overriding UA hidden state
- **Date**: 2026-05-16
- **By**: implementer (B8)
- **Context**: The `<dialog>` element is hidden by the browser UA stylesheet when it does
  not have the `open` attribute (`display:none`). Applying `display:flex` unconditionally
  on `.modal` overrides that UA rule, making closed dialogs visible in the DOM (breaking
  the "Closed" story test and WCAG visibility requirements).
- **Decision**: The `display:flex` (and `align-items`/`justify-content`) rules that centre
  `.modal-inner` are placed on `.modal[open]` rather than `.modal`. The `.modal` base rule
  retains `position:fixed`, `inset:0`, `border:none`, `padding:0`, `background:transparent`,
  `max-width`, and `max-height`. This lets the UA `display:none` rule remain active for
  the closed state while still providing correct flex-centering when the dialog is shown.
- **Consequences**: Correct `toBeVisible()` / `not.toBeVisible()` test results in Storybook.
  No visual change when the dialog is open. CSS is still fully scoped. The `showModal()`
  call sets the `open` attribute on the `<dialog>` automatically, so the selector is
  always in sync with the controlled state.
- **Supersedes**: none

## D14: B9 pattern components use CSS BEM-style variant modifiers (`--variant`) rather than class suffixes (`.variant`)
- **Date**: 2026-05-16
- **By**: spec-writer (B9)
- **Context**: The reference `patterns.css` uses single-word class suffixes on the root
  element (`.alert.ok`, `.alert.amber`) rather than BEM-style modifiers
  (`.alert--ok`, `.alert--amber`). In Svelte scoped CSS, single-word modifier classes
  collide with Svelte's internal scoping hash and can produce hard-to-debug specificity
  issues if a consumer also passes a class like `ok` via `...rest`.
- **Decision**: All pattern component variant classes use BEM double-hyphen modifiers
  on the root element (`alert--ok`, `alert--amber`, `stat-value--ok`, `kv-val--amber`,
  `progress-fill--danger`, `cta-block`, etc.). Child element classes retain the original
  single-segment names (`.alert-tag`, `.stat-label`, etc.). This keeps parity with the
  reference design while avoiding root-level class collisions.
- **Consequences**: The CSS selectors in each component's `<style>` block differ slightly
  from `patterns.css` (modifier format only; visual output is identical). Implementers
  must write `.alert--ok` not `.alert.ok`.
- **Supersedes**: none

## D15: Alert uses `role="status"` uniformly across all variants
- **Date**: 2026-05-16
- **By**: spec-writer (B9)
- **Context**: The `danger` variant of `Alert` would be more semantically correct with
  `role="alert"` (assertive live region), which interrupts screen reader narration
  immediately. The other three variants (`ok`, `amber`, `info`) are correctly `role="status"`
  (polite). Using different roles per variant adds conditional logic and a surface for bugs.
- **Decision**: All four `Alert` variants use `role="status"` in B9. The implementer may
  optionally set `role={variant === 'danger' ? 'alert' : 'status'}` without spec deviation.
  This is documented in Open Questions OQ-1 of the B9 spec.
- **Consequences**: Screen readers on `danger` alerts use polite interruption rather than
  assertive. Acceptable for the current use cases (inline banners, not transient system
  alerts). The a11y addon will not flag this as a violation.
- **Supersedes**: none

## D8: Nav breadcrumb descoped from B6
- **Date**: 2026-05-16
- **By**: spec-writer
- **Context**: R5 lists "breadcrumb support" and the design bundle shows `// ~ / SECTION`
  inline in the brand area. Implementing this requires route awareness (SvelteKit
  `$page` store or a `crumbs` prop array) and non-trivial brand-area markup that differs
  from the wordmark-only brand.
- **Decision**: B6 delivers the `Nav` component with the wordmark brand area only (no
  breadcrumb path). A `crumbs` prop / snippet can be added in a follow-up item (B6b or
  B11). This keeps B6 focused and avoids coupling `Nav` to SvelteKit internals.
- **Consequences**: The brand area is simpler. The breadcrumb requirement remains open
  in `requirements.md` R5. `Nav` does not import from `$app/navigation` or `$app/stores`.
- **Supersedes**: none

## D16: Accordion uses native `<details>`/`<summary>` — no JS expand/collapse
- **Date**: 2026-05-16
- **By**: spec-writer (B10)
- **Context**: R10 specifies "SSR-safe (no layout shift on hydration)". The reference
  HTML (`17-components-accordion.html`) uses a JavaScript click handler toggling `.open`
  and `.hidden` classes. Two implementation options were considered: (a) the JS class-
  toggle approach wrapped in a Svelte `$state`/`$effect`, or (b) native `<details>`/
  `<summary>` elements which expand/collapse without any JavaScript.
- **Decision**: Use native `<details>`/`<summary>`. The `<details>` element's `open`
  HTML attribute controls expand/collapse state. Initial open state is set via the
  `open` prop, which hydrates without JS. No `$state` or `$effect` is needed in
  `AccordionItem`. The CSS icon rotation uses `details[open] .acc-icon` selectors
  (no JS). This is the simplest SSR-safe approach: the component renders correctly on
  the server and requires zero JavaScript for the fundamental open/close behaviour.
- **Consequences**: Svelte does not need to manage open/close state in `AccordionItem`.
  After hydration the browser owns the open state (native DOM behaviour). Consumers who
  need full programmatic control can pass a reactive `open` prop from a parent `$state`.
  CSS `interpolate-size` animations for smooth height transitions are not possible with
  pure `<details>` in all current browsers — animated expand/collapse is explicitly out
  of scope for B10.
- **Supersedes**: none

## D17: Tabs uses `<button role="tab">` — not `<div>` click targets
- **Date**: 2026-05-16
- **By**: spec-writer (B10)
- **Context**: The reference HTML (`20-components-tabs.html`) uses `<div class="tab">`
  elements as click targets. Divs require manual `tabindex`, `role="tab"`, and keyboard
  handlers to be accessible.
- **Decision**: Each tab is a `<button>` element with `role="tab"`. This gives native
  keyboard focus, Enter/Space activation, and correct AT semantics at zero extra cost.
  The ARIA tab-panel pattern (arrow-key navigation) is a known gap (OQ-2 in the B10
  spec) and is non-blocking for B10.
- **Consequences**: Tab buttons can be styled to look like the reference divs via CSS
  (`border: none; background: transparent`). The `tablist` container uses a `<div>` with
  `role="tablist"`. Panel switching is driven by Svelte `$state` (`activeId`).
- **Supersedes**: none

## D18: B13 composition refactor — three-pattern Svelte scoping strategy
- **Date**: 2026-05-16
- **By**: spec-writer (B13)
- **Context**: Svelte scoped CSS cannot style elements rendered by a child component.
  Higher-order components that previously applied flex/grid CSS directly on a `<div>`
  cannot simply replace that `<div>` with `<Stack>` and then use the parent's `<style>`
  to style the Stack's root element. Three distinct situations arise: no extra styles
  needed, static styles only, and hover/pseudo/descendent styles.
- **Decision**: The B13 spec establishes three patterns in priority order: (1) use the
  primitive directly (no extra styles, drop the custom class); (2) pass static CSS via
  the `style=` prop on the primitive (no hover/pseudo-element); (3) keep a named wrapper
  div for hover/pseudo/descendent rules and put the layout primitive inside it. The
  implementer must choose the correct pattern per element — no single pattern fits all.
- **Consequences**: Some elements will have a wrapper div that did not exist before (e.g.
  `.card-cta` stays as a wrapper for the hover descendent rule; `Spread` goes inside).
  This adds one level of nesting in those cases but keeps scoped CSS correct and avoids
  the `:global()` escape hatch, which would leak styles.
- **Supersedes**: none

## D20: Layout primitives and Button accept `class` prop via ClassValue merging
- **Date**: 2026-05-16
- **By**: implementer (B13)
- **Context**: `Stack`, `Inline`, `Spread`, and `Button` originally rendered
  `class="stack"` (etc.) as a literal string attribute. When a consumer passed
  `class="foo"` via `...rest`, Svelte's attribute merging was overridden, so the
  primitive class was lost. This broke B13 AC tests and prevented `<Stack class="accordion">`
  from producing an element with both classes.
- **Decision**: All four primitives extract `class` explicitly from `$props()` and
  merge it with the component's own class using Svelte's array ClassValue syntax:
  `class={['stack', klass]}`. The Props interface declares `class?: ClassValue | null`
  (matching Svelte's own `HTMLAttributes.class` type). The `HTMLAttributes<HTMLDivElement>`
  base is removed from layout primitive interfaces to avoid TypeScript event-handler
  conflicts when callers pass anchor (`as="a"`) or other element attributes via `...rest`.
  The `[key: string]: unknown` index signature remains for full `...rest` forwarding.
- **Consequences**: Consumers can pass `class="my-class"` to any layout primitive or
  Button and the element will have both the primitive class and the consumer class.
  TypeScript no longer complains about anchor event types being passed to Stack/Inline/Spread.
  The tradeoff is that the Props interface is slightly less strict (no HTMLAttributes base),
  but `[key: string]: unknown` already provided the same effective permissiveness.
- **Supersedes**: none

## D21: B14 Colors story uses composition pattern (multiple Text instances in slot)
- **Date**: 2026-05-16
- **By**: test-writer (B14)
- **Context**: The `Text` `Colors` story must assert inline-style output for all 7 color
  tokens. Because `component:` in `defineMeta` renders exactly one component instance per
  story (wrapping the slot), seven separate stories would be needed to test each color
  value individually, or an alternative multi-instance approach is required.
- **Decision**: The `Colors` story uses a composition pattern: `component:` is kept in
  `defineMeta` (for autodocs), and the story slot renders multiple `<Text>` children with
  `data-testid` attributes for each color variant plus a no-color control. The `play`
  function queries each by `data-testid` and asserts the inline style attribute. This
  follows the precedent set by `Led.composition.stories.svelte` and `TagPill.composition.stories.svelte`.
- **Consequences**: The `Colors` story is a single test entry covering all 7 color ACs
  (AC-10 through AC-14). The `data-testid` query is a last-resort per the stories guide,
  justified here because the Text elements have no accessible role or visible-text
  distinguisher (all contain generic colour sample text). The Colors story does NOT use
  a separate `.composition.stories.svelte` file because the primary file keeps `component:`
  and the slot children are additional `<Text>` instances — Storybook wraps the outermost
  story slot, not the nested children.
- **Supersedes**: none

## D19: B11 tokens stories — replace 4 existing stories with 3 restructured ones
- **Date**: 2026-05-16
- **By**: spec-writer (B11)
- **Context**: `tokens.stories.svelte` was written in B2 with 4 stories (`Color Tokens`,
  `Type Scale`, `Labels`, `Semantic Elements`). B11 specifies 3 canonical catalogue
  stories (`Color Palette`, `Typography Scale`, `Spacing Scale`). Replacing 4 with 3
  reduces the total story count by 1 (from 156 to 155 if no new stories are added
  elsewhere), which may conflict with the "156 tests still pass" requirement.
- **Decision**: The 3 new token stories replace the 4 existing ones. The story count
  drops by 1 net (before accounting for new stories added in the consistency pass). The
  "156 tests still pass" requirement means no existing test assertions are broken, not
  that the story count stays at exactly 156. New stories in Spread, Rule, Card,
  ProjectCard, and CtaBlock will bring the total well above 156. OQ-3 in the spec
  documents this interpretation.
- **Consequences**: The existing `Color Tokens`, `Type Scale`, `Labels`, and `Semantic
  Elements` stories are removed. Their play function assertions are partially absorbed
  into the new `Color Palette` and `Typography Scale` stories. The `Semantic Elements`
  and `Labels` story content is not carried forward (out of scope per the spec's
  Out of scope section).
- **Supersedes**: none

## D22: B15 Select keyboard — aria-activedescendant on trigger button, not on listbox
- **Date**: 2026-05-16
- **By**: spec-writer (B15)
- **Context**: The WAI-ARIA Listbox pattern can be implemented with DOM focus either on
  the listbox container (`<ul role="listbox">`) or on an external control that opens the
  list. In `Select`, DOM focus stays on the trigger `<button>` when the panel is open
  (users Tab to the trigger; clicking it opens the panel without moving focus away). This
  means `aria-activedescendant` must be placed on the focus owner (the trigger) rather
  than on the `<ul>`.
- **Decision**: `aria-activedescendant="select-opt-{i}"` is set on the trigger `<button>`
  when the panel is open and a highlight index is active. Each `<li role="option">` gets
  `id="select-opt-{i}"`. This model keeps focus on the trigger throughout the panel
  interaction. The `<ul>` itself does not receive focus or `aria-activedescendant`.
- **Consequences**: Some screen readers may announce option changes less reliably than
  they would with roving DOM focus on `<li>` elements (documented in OQ-1 of B15 spec).
  A roving-tabindex refactor remains possible in a future item without a breaking API
  change.
- **Supersedes**: none

## D23: B15 Tabs keyboard — automatic activation model chosen
- **Date**: 2026-05-16
- **By**: spec-writer (B15)
- **Context**: WAI-ARIA APG describes two Tabs activation models: (a) automatic —
  arrow keys move focus AND activate the panel immediately; (b) manual — arrow keys
  move focus only, Space/Enter activates. The current Tabs component switches panels
  instantly (no async loading), making automatic activation the natural choice and
  consistent with common browser tab-bar behaviour.
- **Decision**: ArrowLeft/ArrowRight/Home/End on a tab button both move DOM focus AND
  set `activeId` to the target tab in the same event handler, with no intermediate
  "focused but inactive" state.
- **Consequences**: Simpler implementation (one state mutation per key press). Users who
  expect to browse tabs without activating them cannot do so — this is the trade-off of
  automatic activation. If a consumer needs manual activation, that would require a new
  `activationMode` prop (out of scope for B15).
- **Supersedes**: none

## D24: B16 Field enhancement uses Svelte context to auto-inject ARIA attributes into child controls
- **Date**: 2026-05-16
- **By**: spec-writer (B16)
- **Context**: D11 left ARIA wiring (`aria-invalid`, `aria-describedby`, `id`) as the
  consumer's responsibility when using `Field`. B16 addresses this ergonomics gap without
  coupling `Field` to specific control types.
- **Decision**: `Field` calls `setContext('field', { inputId, hintId, hasHint, hasError })`
  with reactive values. Each form control (`Input`, `Textarea`, `Select`, `Checkbox`,
  `Radio`, `Switch`) reads this context via `getContext('field')` and — when present —
  automatically applies `id`, `aria-describedby`, and `aria-invalid` to the rendered
  element. This keeps `Field` as a pure layout/label wrapper with no import dependency on
  any specific control type, while giving controls the information they need without
  consumer boilerplate. The context key `'field'` and the `FieldContext` interface are
  defined in a shared `src/lib/components/forms/field-context.ts` module.
- **Consequences**: Consumers no longer need to manually pass `id`, `aria-describedby`,
  and `aria-invalid` when using `Field`. Backward-compatible: controls outside `Field`
  receive no context and behave as before. Dynamic error changes (error prop flipping
  after initial mount) may not propagate reactively via context — this is documented as
  OQ-1 in the B16 spec and requires verification by the test-writer.
- **Supersedes**: D11 (partially — D11's consumer-responsibility approach was correct for
  B7; D24 supersedes it for B16 onwards)

## D25: B18 Toast uses `role="alert"` for danger variant, `role="status"` for ok/amber
- **Date**: 2026-05-16
- **By**: spec-writer (B18)
- **Context**: B9 `Alert` deferred the `role="alert"` vs `role="status"` question (OQ-1
  in B9 spec, D15). Static inline banners (`Alert`) are authored by the page designer and
  are present in the DOM at load time — polite `role="status"` is acceptable because the
  user is aware of the page context. Toasts, by contrast, appear unexpectedly at runtime
  driven by application events. A `danger` toast represents a critical error (connection
  lost, thermal fault) that the user must be made aware of immediately, regardless of what
  the screen reader is currently narrating.
- **Decision**: `Toast.svelte` computes `role` via `$derived`:
  `const role = $derived(variant === 'danger' ? 'alert' : 'status')`.
  The root element also gets `aria-live` set accordingly (`assertive` for danger, `polite`
  for ok/amber). All three variants also carry `aria-atomic="true"` to ensure the full
  message is read when the region updates.
- **Consequences**: Danger toasts interrupt the screen reader immediately. Ok and amber
  toasts are announced politely when the reader is idle. This matches the semantic
  intent of the ARIA live region spec. `Alert.svelte` (B9) is not changed — it remains
  uniformly `role="status"` for its static banner use case.
- **Supersedes**: D15 (for the Toast context; D15 remains applicable to `Alert`)

## D26: Prose component uses `.prose :global(element)` — scoped-ancestor-chained global selectors
- **Date**: 2026-05-16
- **By**: spec-writer (B20)
- **Context**: mdsvex (and any markdown processor) inserts h1–h4, p, a, ul, ol, li, code, pre,
  blockquote, table, th, td, img, and hr as dynamic children of the wrapper component.
  Svelte's compiler cannot add its scoping attribute to these elements because they are not
  present in the component template — they arrive at runtime as slot/children content. The
  standard three-pattern strategy from `composition-limits.md` does not apply here because the
  elements are neither rendered by a child Svelte component nor controlled by a layout primitive.
- **Decision**: `Prose.svelte` uses `.prose :global(element)` selectors throughout its
  `<style>` block. This syntax is valid in Svelte: the `.prose` part is scoped to the
  component (only this component's root element gets the class), and `:global(element)`
  reaches arbitrarily deep into its DOM subtree. Because `.prose` is unique to this component,
  the global selectors are effectively scoped to the prose container and do not leak into
  the rest of the page. All colour and typography values use `var(--token)` custom
  properties so both palettes work without any JavaScript.
- **Consequences**: This is the intended Svelte escape hatch for styling externally-sourced
  DOM subtrees. The CSS is NOT global — it is restricted to descendants of the `.prose`
  element rendered by this component. Any future global `.prose` class added to `app.css`
  would conflict; this class name must remain reserved for this component.
- **Supersedes**: none

## D27: B21 docs are hand-written and reviewer-verified — no play-function tests
- **Date**: 2026-05-16
- **By**: spec-writer (B21)
- **Context**: B21 produces only Markdown files in `docs/`. The project's testing approach
  (D1) is Storybook play functions for component behaviour. Play functions cannot validate
  the accuracy of prose documentation — there is nothing to render in a browser. A
  TypeDoc or JSDoc generation approach would conflict with the "no generated content"
  requirement and B19's responsibility for JSDoc annotations.
- **Decision**: The `test-writer` for B21 writes a single file-presence check (Bash
  `ls docs/` or a minimal Vitest `existsSync` assertion for all ten files). Content
  accuracy — prop table correctness, token values, usage example validity — is a
  **reviewer task**: the reviewer agent reads each doc file and cross-checks it against
  the corresponding source `.svelte` file and `tokens.css`. This is explicitly called
  out as a human/agent review task in the spec's Verification approach section.
- **Consequences**: No play functions are added for B21. The reviewer pass is more manual
  than for code items. If a prop changes in a future item, `docs/` must be updated
  manually (no auto-sync). B19 handles JSDoc annotations; B21 handles narrative docs.
- **Supersedes**: none

## D28: B19 JSDoc placement — two acceptable patterns; implementer verifies autodocs render
- **Date**: 2026-05-16
- **By**: spec-writer (B19)
- **Context**: Storybook autodocs for Svelte 5 components can read JSDoc from two
  placements: (a) a `/** @param ... @default ... */` block immediately above the
  `let { ... } = $props()` line, or (b) inline `/** ... */` comments above each field
  in the `interface Props` declaration. The correct placement depends on what
  `@storybook/addon-svelte-csf` version 5.x reads at runtime — this is not definitively
  documented for Svelte 5 runes mode.
- **Decision**: The B19 spec (AC-16) accepts either placement. The implementer must verify
  on one component (recommended: `Button.svelte`) that the autodocs prop table renders the
  annotation before annotating the full component set. If neither placement works, OQ-3
  should be escalated as a blocker.
- **Consequences**: Implementation may require a brief discovery step before the annotation
  pass begins. The 80% annotation density requirement (AC-18) is the measurable target
  regardless of placement style.
- **Supersedes**: none

## D29: B16 Accessible hiding pattern for Checkbox/Radio native inputs
- **Date**: 2026-05-17
- **By**: implementer (B16)
- **Context**: The spec says to hide the native `<input>` visually with
  `opacity: 0; position: absolute; width: 0; height: 0`. However,
  `@testing-library`'s `toBeVisible()` considers `opacity: 0` elements invisible,
  causing the "DefaultUnchecked" and "Indeterminate" stories to fail with
  "Received element is not visible".
- **Decision**: Use the classic accessible-hide pattern instead:
  `position: absolute; width: 1px; height: 1px; margin: -1px; clip: rect(0,0,0,0); overflow: hidden; white-space: nowrap`.
  This keeps the element in the accessibility tree (so `getByRole` works), is considered
  visible by testing-library (so `toBeVisible()` passes), and is visually imperceptible
  at 1px clipped.
- **Consequences**: Slight deviation from the literal spec wording but fully spec-compliant
  in behaviour — the input is invisible to the eye and accessible to AT and tests.
- **Supersedes**: none

## D30: B16 Field context reactivity — getter object pattern
- **Date**: 2026-05-17
- **By**: implementer (B16)
- **Context**: OQ-1 in the B16 spec notes that Svelte 5 context is read once at
  component initialisation. Passing a plain object with `$derived` properties does not
  propagate updates to `getContext` consumers.
- **Decision**: `Field` uses a getter-based plain object (`{ get inputId() {...}, ... }`)
  set via `setContext`. JavaScript getters are evaluated lazily each time the property
  is accessed, so child components reading context properties inside `$derived` blocks
  (or Svelte's reactive template evaluation) will pick up the latest values from the
  parent's reactive state. This avoids the Svelte 4 store pattern while keeping
  reactivity correct.
- **Consequences**: Dynamic `error` prop changes on `Field` propagate correctly to nested
  controls without remounting. This resolves OQ-1 as non-blocking.
- **Supersedes**: D11 (which documented the ARIA wiring gap as known trade-off).

## D31: B24 style cleanup — two-prop threshold for layout primitive container replacement
- **Date**: 2026-05-17
- **By**: spec-writer (B24)
- **Context**: B24 needs a clear rule for when a `style=` prop on a layout primitive
  warrants replacement with a scoped element. Single-property overrides (e.g.
  `style="width: 100%;"`) are sanctioned by pattern 1 in `composition-limits.md` and
  are common across the codebase. Multi-property overrides on structural regions are the
  problem pattern.
- **Decision**: Two or more CSS declarations on a layout primitive that also functions as
  a named structural region (has a `class=` prop or is the outermost element of a
  component) triggers replacement with a native scoped element + scoped CSS. Single-prop
  overrides are acceptable regardless of position. Reactive style values (e.g.
  `style="width: {value}%"`) are never moved to scoped CSS regardless of property count.
- **Consequences**: This threshold produces 12 container replacements across 6 files in
  B24 (SectionHead, SectionFoot, PageHero, Modal, ProductCard/ProjectCard/NoteCard cards,
  Nav). It leaves single-prop overrides in Accordion, ProgressBar, and several Text
  elements untouched. The rule is conservative: it only fires when a layout primitive is
  clearly acting as a named container, not merely passing through layout props.
- **Supersedes**: none

## D32: B25 Spread default gap is `none`, not the legacy hardcoded `var(--u2)`
- **Date**: 2026-05-17
- **By**: spec-writer (B25)
- **Context**: When adding the `gap` prop to `Spread`, a default value must be chosen.
  The current implementation hardcodes `gap: var(--u2)` (16 px) in scoped CSS with no
  prop. Two candidates exist: (a) `'sm'` (16 px) — preserves the current pixel output
  for all callers; (b) `'none'` (0 px) — reflects that `Spread` is space-between by
  design and internal gap is rarely needed.
- **Decision**: Default is `'none'`. Spread's primary purpose is `justify-content:
  space-between`, which already creates visual distance between children at the container
  level. An additional `gap` value prevents children touching only when the container is
  exactly full, which is an edge case. Auditing all current call sites (`SectionFoot`,
  `ProjectCard`, `ProductCard` ×2, `ProgressBar`, `KvList`, `NoteCard` ×2, `Modal`)
  shows none of them have adjacent children that would collide without a gap — they all
  rely on space-between semantics. `CtaBlock` is the sole exception and it is migrated to
  `gap="md"` explicitly. Defaulting to `none` means existing callers that did not pass
  `gap` are unaffected (they will now receive 0 px instead of 16 px — a difference only
  visible if two children are adjacent in a full-width container with no space-between
  breathing room, which none of the current callers exhibit).
- **Consequences**: All existing `<Spread>` call sites that do not pass `gap` may see a
  visual change only if their children were relying on the hardcoded 16 px gap for
  collision avoidance rather than on the space-between layout itself. The reviewer must
  verify the visual output of `CtaBlock`, `SectionFoot`, `ProductCard`, `ProjectCard`,
  `KvList`, `ProgressBar`, `NoteCard`, and `Modal` stories after the change.
- **Supersedes**: none

## D33: B26 test-writer — NaturalDefaults and DefaultCase use composition-in-slot pattern
- **Date**: 2026-05-17
- **By**: test-writer (B26)
- **Context**: `NaturalDefaults` (AC-8) must assert computed font-size for all four `Text`
  variants without a `size` prop. `DefaultCase` (AC-21) must assert `textTransform` for
  `mono` and `body` without a `case` prop. Both require multiple independent `<Text>`
  instances in a single story. The primary `Text.stories.svelte` has `component: Text` in
  `defineMeta`, so each story slot is wrapped by one outer `<Text>` instance.
- **Decision**: Both stories use the same composition-in-slot pattern established by `Colors`
  (D21): `args` set an innocuous outer variant (`body`) and the slot contains multiple
  `<Text data-testid="...">` instances as children. Play functions query each by `data-testid`
  and assert `getComputedStyle`. A separate `.composition.stories.svelte` file is not
  needed — the inner `<Text>` children are not double-wrapped by the outer component, just
  nested as slot content.
- **Consequences**: `NaturalDefaults` and `DefaultCase` pass today (natural defaults are
  already correct from global classes) and serve as regression guards ensuring implementation
  does not break the no-prop baseline. `data-testid` queries are justified per the stories
  guide: there is no accessible role or unique visible text to distinguish the variants.
- **Supersedes**: none

## D34: B27 Inline align prop uses `data-align` attribute pattern; default is `center`
- **Date**: 2026-05-17
- **By**: spec-writer (B27)
- **Context**: `Inline` hardcodes `align-items: center` in its base `.inline` CSS rule.
  Two call sites need `align-items: baseline` and currently work around this via
  `style="align-items: baseline;"`. A typed `align` prop removes the override.
- **Decision**: Add `align?: AlignValue` to `Inline.svelte` where
  `AlignValue = 'start' | 'center' | 'end' | 'baseline' | 'stretch'`. Default is
  `'center'` — preserving the existing rendered output for all current callers. The
  prop is forwarded as a `data-align` attribute on the root element and resolved
  via CSS attribute selectors (`.inline[data-align="start"] { align-items: flex-start }`,
  etc.) in the component's `<style>` block, mirroring the `data-gap` pattern from B25.
  The hardcoded `align-items: center` in the base `.inline` rule is removed; it is
  replaced by `.inline[data-align="center"] { align-items: center }`.
- **Consequences**: No existing caller is broken (default is `center` = current value).
  ProductCard and SectionHead migrate from `style="align-items: baseline;"` to
  `align="baseline"`. The `AlignValue` type is local to `Inline.svelte` (no shared
  module) — same convention as `GapSize` in B25.
- **Supersedes**: none

## D35: B27 test-writer strategy — `style=` absence assertions for scoped CSS migration
- **Date**: 2026-05-17
- **By**: test-writer (B27)
- **Context**: Part 2 of B27 moves inline `style=` attributes on layout primitives to
  scoped CSS inside their parent components. The net computed CSS is unchanged, so
  assertions on computed values would trivially pass both before and after implementation.
- **Decision**: For each scoped CSS migration, assert that the affected element's
  `getAttribute('style')` returns `null`. This fails today (inline `style=` is present)
  and passes after implementation (inline `style=` is removed). This is the minimal
  provably-failing test for a value-preserving CSS move.
- **AC-16 exception**: `Modal.svelte`'s bare `:global(.modal-title)` selector change is
  a CSS scope fix, not an inline-style removal. There is no inline `style=` to assert
  absent, and play functions cannot inspect CSS selector text. No failing test is written
  for AC-16; the implementer must verify by code review and the `pnpm check` run.
- **Consequences**: Every `style=` absence test fails before B27 implementation and
  passes after; all 250 pre-existing tests remain green throughout.
- **Supersedes**: none

## D36: B27 — ToastVariant renamed from success/warning/error to ok/amber/danger
- **Date**: 2026-05-17
- **By**: implementer (B27)
- **Context**: The `ToastVariant` in `stores/toast.ts` and `Toast.svelte` used
  `'success' | 'warning' | 'error'` but the ToastRegion stories (and the wider design
  token system) used `'ok' | 'amber' | 'danger'`. The mismatch caused the
  `ToastRegion > ThreeVariants` test to fail (danger toast got `role="status"` instead
  of `role="alert"`).
- **Decision**: Rename `ToastVariant` to `'ok' | 'amber' | 'danger'` throughout
  (`toast.ts`, `Toast.svelte`, `Toast.stories.svelte`). This aligns the component API
  with the design token naming convention used by every other component (Led, Alert,
  StatCard, ProgressBar, etc.).
- **Consequences**: Any external caller using old names (`'success'`, `'warning'`,
  `'error'`) must update. Only `Toast.stories.svelte` was an internal caller — updated
  in this item.
- **Supersedes**: none

## D37: B31 test-writer — `resolveTokenFgColor` for text/border assertions vs `resolveTokenColor` for background assertions
- **Date**: 2026-05-18
- **By**: test-writer (B31)
- **Context**: `storybook-utils.ts` exports two token resolvers: `resolveTokenColor`
  (probes via `background-color`) and `resolveTokenFgColor` (probes via `color`).
  The existing Error State story used `resolveTokenColor("--danger")` for a
  `borderColor` assertion. For B31, `--ink` is a foreground ink token; asserting it
  via `backgroundColor` would resolve incorrectly against the token's RGB.
- **Decision**: Use `resolveTokenFgColor` for `color` and `outlineColor` assertions
  (e.g. `--ink`, `--amber` as text/outline accent). Use `resolveTokenColor` for
  `backgroundColor` and `borderTopColor` assertions (e.g. `--bg-sunken`, `--rule`,
  `--rule-strong`, `--amber` as border token). This matches how the browser computes
  each channel.
- **Consequences**: `resolveTokenFgColor` is now imported alongside `resolveTokenColor`
  in `Select.stories.svelte`. Future stories should apply the same split.
- **Supersedes**: none

## D38: Primitives first — always use design system primitives in higher-order components
- **Date**: 2026-05-18
- **By**: user
- **Context**: The B28 spec-writer draft replaced `<Button>` and `<Inline>` with raw
  `<button>` and plain div elements, citing amber ghost-fill regressions. The user
  rejected this approach as inconsistent with a unified design system.
- **Decision**: Higher-order components (Nav, Modal, PageHero, cards, etc.) must always
  use design system primitives (`Button`, `Inline`, `Stack`, `Breadcrumb`, `Led`, etc.)
  rather than raw HTML elements. If a primitive cannot satisfy the visual requirement,
  that is a signal to fix or extend the primitive — not to bypass it. The only acceptable
  exceptions are structural elements with no primitive equivalent (e.g. `<nav>`, `<header>`,
  `<ul>`, `<details>`). Additionally: minimise `style=` prop usage; prefer scoped CSS
  class rules. Minimise custom CSS; prefer primitive props.
- **Consequences**: All agents must audit higher-order component implementations against
  this rule. Specs must name which primitive handles each interactive or layout element.
  If a primitive's default styling conflicts with a higher-order context, the fix is a
  new variant or prop on the primitive, not a raw element substitution.
- **Supersedes**: none

## D39: B34 — Modal visual redesign: 12px mono title, variant icons in body, ink-faint close
- **Date**: 2026-05-18
- **By**: user
- **Context**: After B33 changed the Modal title to `<Heading h3>` (24px sans), the user reviewed the rendered result and preferred a compact mono label matching the existing Dexterlabs UI language. The variant icons (confirm/destructive) were also moved from the header to the body, and the close button was made ink-faint.
- **Decision**: Modal title is `<Text variant="mono" size="xs" as="h2">` (12px mono uppercase). Variant icons (40px circle outline, amber/red) live in the modal body in a flex hstack with the content — not in the header. Close button is a plain `<button>` (not `<Button variant="ghost">`) styled ink-faint 18px. Modal inner background is `--overlay` (`rgba(7,9,8,0.85)`). Footer is `justify-content: flex-end`.
- **Consequences**: B33 spec updated with a note that subsequent redesign superseded the h3-heading AC. Stories consolidated 6→3 (Default, Confirm, Destructive).
- **Supersedes**: none (B33 spec note documents the deviation)

## D40: B35 — Alert moved to feedback; AlertVariant aligned with ToastVariant
- **Date**: 2026-05-18
- **By**: user
- **Context**: Alert existed in `patterns/` but belongs semantically with Modal, Toast, and ToastRegion. Separately, D36 had renamed ToastVariant to `ok/amber/danger` for consistency with Alert — but the user prefers the more descriptive `success/warning/error/info` naming.
- **Decision**: Alert moves to `src/lib/components/feedback/`. AlertVariant is `'success' | 'warning' | 'error' | 'info'`. ToastVariant stays `'success' | 'warning' | 'error'`. The two sets now align on shared values. CSS token references (`--ok`, `--amber`, `--danger`, `--cyan`) are unchanged.
- **Consequences**: `patterns/index.ts` no longer exports Alert; `feedback/index.ts` does. Alert stories move to `Feedback/Alert` in Storybook. D36 is superseded.
- **Supersedes**: D36

## D41: B35 — Dismiss button belongs inside Alert via ondismiss prop
- **Date**: 2026-05-18
- **By**: user
- **Context**: Initial B35 implementation placed the dismiss button as a sibling of `<Alert>` inside Toast's outer wrapper div, causing it to render outside the Alert's bordered container. The user pointed this out and asked why Toast isn't just an Alert.
- **Decision**: Alert accepts an optional `ondismiss?: () => void` prop. When provided, Alert renders a plain `<button>` (ink-faint, 18px, `margin-left: auto`) inside its own flex row — inside the bordered container. Toast passes `ondismiss={() => ondismiss(id)}` to Alert and has no separate dismiss button element. The `role`/`aria-live`/`aria-atomic` attributes remain on Toast's outer wrapper.
- **Consequences**: Alert is now optionally dismissible. The dismiss button is always visually inside the bordered Alert box. Future persistent Alert usage that needs a dismiss action can use the same prop.
- **Supersedes**: none

## D42: No play-fn assertions for visual-only changes
- **Date**: 2026-05-19
- **By**: user
- **Context**: B38's spec inflated a 1-line CSS fix (remove `margin-top: 20px` from `SectionFoot`) into 40 per-component play-fn assertions that locked a zero-outer-margin contract in every component's existing stories file. The user pushed back: "drop the damn stories for the visual changes."
- **Decision**: For visual / CSS-only changes (margin, padding, color, font, layout values), do **not** add play-fn assertion stories — neither new stories nor expanded play functions on existing stories — for the purpose of locking the visual contract. Make the source change and rely on the existing stories as visual development surfaces. Play-fn assertions are reserved for **behaviour** (interactions, state, accessibility, conditional rendering, focus management, keyboard nav, etc.), not for asserting computed CSS values.
  - `test-writer` is **skipped** for visual-only bug/feature tracks. Manager dispatches `spec-writer → implementer → reviewer` for those items.
  - `spec-writer` must not write ACs of the form "assert `getComputedStyle(root).margin* === '0px'`" or analogous computed-style locks for clean components. ACs for visual changes name the source-file change and the visual outcome; the reviewer verifies the change by reading the diff and (where useful) opening the affected story in Storybook.
  - Exception: when a computed value is the **observable contract of a behaviour** (e.g. a focus-visible outline appears on Tab, a scroll position lands at a specific Y), an assertion is fine — that is testing behaviour, not visual decoration.
- **Consequences**: Spec pages get shorter and more honest for visual work. Test-writer's queue shrinks. The pipeline for visual fixes is `spec-writer → implementer → reviewer`. `stories-guide.md` gets a new "When NOT to assert" section pointing here.
- **Supersedes**: none

## D43: Text-or-snippet slots use a single `prop?: string | Snippet`
- **Date**: 2026-05-19
- **By**: user (B39 review checkpoint)
- **Context**: B36 introduced the convention of pairing a text prop with a parallel snippet prop (`heading` + `headingContent`, with the snippet taking precedence). B39 was about to add the same pair for `eyebrow` + `eyebrowContent`. The user observed this doubles the prop surface for every text slot a component exposes.
- **Decision**: Component slots that may be either a plain string or arbitrary Svelte markup use a **single** prop typed `string | Snippet`. The component template discriminates at render time with `typeof prop === 'function'`. Examples:
  - `<PageHero eyebrow="// SECTION" />` — string branch wraps in `<Text variant="eyebrow">`.
  - `<PageHero eyebrow={mySnippet} />` — snippet branch renders as-is.
  No parallel `eyebrowContent` / `headingContent` props.
- **Consequences**:
  - B36's `headingContent` prop on `PageHero` is removed in B39; `heading?: string | Snippet` replaces both `heading?: string` and `headingContent?: Snippet`. Same for the new `eyebrow`.
  - Any future text-or-markup slot follows the single-prop pattern. Audit / sweep of other components (existing `*Content` props or candidate slots) is filed as a follow-up.
  - Spec-writer must reach for `prop: string | Snippet` before proposing a parallel `propContent` prop.
  - Documentation must show both string and snippet usages under the same prop name.
- **Supersedes**: B36's two-prop `heading` + `headingContent` pattern.

## D44: B41 — `color: inherit` replaces Shiki fallback in `pre > code`
- **Date**: 2026-05-19
- **By**: spec-writer (B41)
- **Context**: The existing `Prose.svelte` `pre > code` colour was `var(--shiki-foreground, var(--ink))`. MarkdownBody's canonical version uses `color: inherit`, inheriting from the `pre` block (which itself inherits from `.prose`). The B41 paste-ready style block uses `color: inherit`.
- **Decision**: Accept `color: inherit` in B41. The Shiki CSS variable fallback is removed. If active Shiki syntax highlighting is wired up in the future, the colour override lives in the Shiki CSS layer, not in Prose's base stylesheet.
- **Consequences**: In contexts where Shiki is not active (plain `<pre><code>`) the `pre > code` text inherits the prose ink colour correctly. If Shiki is activated without further work, its injected `--shiki-*` variables will not be picked up by Prose automatically — a follow-up item will be needed.
- **Supersedes**: none

## D45: Native CSS nesting required — `:global` blocks and all component `<style>` blocks
- **Date**: 2026-05-19
- **By**: user
- **Context**: The initial B41 implementation used flat `.prose :global(element)` selectors. The user mandated native CSS nesting as a **general rule** across all components, not just Prose.
- **Decision**: All component `<style>` blocks use native CSS nesting wherever elements or states are logically related. For `:global` escapes specifically, use `.host-class { :global { child { … } } }` rather than flat `.host-class :global(child)` selectors. Inside any `:global { }` block, standard CSS nesting applies (`&:hover`, `> child`, nested elements, etc.).
- **Consequences**: Style blocks are more compact and reflect document structure. The flat `.host-class :global(element)` form is banned for new code. Svelte + Vite both support native nesting; no build-tool change needed.
- **Supersedes**: D26 (which sanctioned the flat `.prose :global(element)` form)

## D48: B46 — ProjectCard dual-image palette toggle uses CSS-only `:global([data-palette='paper'])` nesting
- **Date**: 2026-05-19
- **By**: spec-writer
- **Context**: Two `<img>` elements (`.dark-img` / `.light-img`) need to toggle
  visibility based on `[data-palette='paper']` on `<html>`. The selector must reach
  outside the component's own DOM subtree. Options: (a) a Svelte store/reactive prop that
  passes display state as a boolean, or (b) a CSS-only `:global` selector nested inside
  the existing `:global(.project-card)` block.
- **Decision**: CSS-only via native nesting inside `:global(.project-card)`. The
  `.light-img { display: none }` default and the `[data-palette='paper']` override are
  co-located in the `.card-img` nested block. No JavaScript, no Svelte store, no `$effect`.
  This matches the canonical local component approach and keeps the palette toggle
  independent of the component's hydration state (works identically on SSR-rendered HTML).
- **Consequences**: The exact nesting form must compile through Svelte's CSS processor.
  The implementer must verify no flat selectors are introduced (D45). The spec's AC-11
  gives a reference nesting skeleton but allows alternate forms if they satisfy the
  behaviour and D45 constraints.
- **Supersedes**: none

## D46: B42 — Grid collapse stories placed in a separate Grid.collapse.stories.svelte file
- **Date**: 2026-05-19
- **By**: spec-writer
- **Context**: The new container-query collapse stories for B42 require `<Container>` and `<Grid>` to be co-instantiated in the story slot. The primary `Grid.stories.svelte` has `component: Grid` in `defineMeta`, which wraps the story slot with one outer `<Grid>` instance. Nesting another explicit `<Grid>` inside produces a double-render (a grid inside a grid with unintended column inheritance). Forcing the container width via inline style also differs from how the existing static stories work.
- **Decision**: The B42 collapse stories live in a sibling `Grid.collapse.stories.svelte` file with no `component:` set in its `defineMeta`. This follows the composition-story precedent from D9. The primary `Grid.stories.svelte` retains `component: Grid` for autodocs and is only updated to fix the existing play functions (AC-8 through AC-12).
- **Consequences**: Two story files for `<Grid>`. Storybook will show them under `Layout/Grid` and `Layout/Grid Collapse` (or similar title set in the collapse file's `defineMeta`). Play function count increases correctly. No double-render risk.
- **Supersedes**: none

## D47: B45 — Text scoped color removal is visual-only; CtaBlock needs explicit `color="faint"` on eyebrow
- **Date**: 2026-05-19
- **By**: spec-writer
- **Context**: B45 removes three `color` declarations from `Text.svelte`'s scoped CSS. All
  affected callsites were audited. Most are unaffected (they either already pass an explicit
  `color` prop, or a parent `:global` class rule supplies the color). Two callsites require
  attention: (1) `ProjectCard`/`ProductCard` — these are the primary broken cases; they fix
  themselves once the scoped color is removed (hover color flows through). (2) `CtaBlock`
  eyebrow — the only callsite that loses its default color without a replacement mechanism:
  CtaBlock's `.cta-block { color: inherit }` would make the eyebrow inherit page default
  ink instead of faint. Adding `color="faint"` to the eyebrow `<Text>` is the canonical
  prop-based fix per the design system contract.
- **Decision**: B45 is classified as visual-only (D42): test-writer is skipped, pipeline is
  spec-writer → implementer → reviewer. The single code change beyond Text.svelte is adding
  `color="faint"` to the eyebrow `<Text>` in `CtaBlock.svelte`.
- **Consequences**: The visual-only classification means no new play-fn assertions are added.
  The reviewer verifies hover color in `ProjectCard` and `ProductCard` Storybook stories,
  and confirms eyebrow faint color in `CtaBlock`. `NoteCard`'s existing `:global(.note-lede)`
  rule is expected to continue supplying the lede's dim color; the implementer must confirm
  this and fall back to `color="dim"` on the `<Text>` if not.
- **Supersedes**: none

## D49: B47 — ProductCard uses plain `<p class="card-desc">` for description, mirroring ProjectCard
- **Date**: 2026-05-20
- **By**: spec-writer
- **Context**: ProductCard's description prop was rendered via `<Text variant="mono">`, applying mono 14 px. The correct treatment is sans body 16 px (prose, not metadata). The natural fix is a scoped `<p class="card-desc">` with explicit font-family/size rules — exactly what ProjectCard already does.
- **Decision**: Replace `<Text variant="mono" case="none" color="dim" class="card-desc">` with `<p class="card-desc">` and a scoped CSS rule (`font-family: var(--sans); font-size: var(--t-body); color: var(--ink-dim); line-height: 1.4; margin: 0`). This mirrors ProjectCard's implementation identically and avoids a `:global()` workaround to override Text's variant defaults.
- **Consequences**: `description` is no longer rendered via the `Text` primitive in ProductCard. This is an accepted deviation from D38 for this specific slot — a plain `<p>` is the semantic element for body prose, and forcing `<Text>` here would require fighting its variant defaults. The `Text` primitive is still used for all other spans (SKU eyebrow, price, stock label, CTA label).
- **Supersedes**: none

## D50: B48 — Nav controlled mode requires both `palette` and `onPaletteToggle`; partial props treated as uncontrolled
- **Date**: 2026-05-20
- **By**: spec-writer
- **Context**: When specifying the controlled/uncontrolled boundary for Nav's palette
  toggle, a choice had to be made about what to do when only one of the two props is
  supplied. Two options: (a) either prop alone activates partial controlled behaviour
  (e.g. only `onPaletteToggle` suppresses localStorage writes); (b) both must be
  present to activate controlled mode; partial supply is treated as uncontrolled.
- **Decision**: Both `palette` and `onPaletteToggle` must be provided to activate
  controlled mode. If only one is supplied, Nav falls back to full uncontrolled
  behaviour (internal `$state`, localStorage read/write, `data-palette` mutation) as
  if neither prop were provided. This avoids a half-controlled state where the glyph
  and the DOM attribute can diverge unpredictably.
- **Consequences**: Consumers who accidentally pass only one prop get uncontrolled
  behaviour silently. The spec documents both mixed-mode cases (AC-10, AC-11) so the
  test-writer can verify the fallback. The website's correct usage always passes both
  props together.
- **Supersedes**: none

## D51: B49 — Nav menu dismiss includes Escape; outside-click via $effect-managed document listener
- **Date**: 2026-05-21
- **By**: spec-writer
- **Context**: B28 deliberately left click-outside-to-close out of scope for the
  `<details>`-based mobile menu. B49 adds it. Two scoping choices arose: (1) whether to
  also add Escape-to-close (the literal bug report only mentions clicking outside), and
  (2) how to keep the document listener SSR-safe and leak-free given the menu only
  renders when `links` is non-empty.
- **Decision**: (1) Include Escape-to-close as part of the same dismiss behaviour — it
  is idiomatic for dismissible overlays and shares the listener lifecycle, so the marginal
  cost is near zero. It is flagged as a non-blocking OQ so it can be dropped if it proves
  awkward, but the default is in-scope. (2) Require the document listener(s) to be
  attached/detached inside an `$effect` (browser-guarded per D7) with a returned cleanup;
  the implementer may keep one always-on listener that early-returns when closed, or
  attach-while-open — either is acceptable provided no duplicate handlers accumulate. The
  ACs target the `<details>` `open` attribute and dispatched DOM events rather than the
  720px media-query visibility, so they are testable at the wide Storybook viewport.
- **Consequences**: Behaviour-only change; markup, CSS, palette/breadcrumb logic
  unchanged. The `$effect` must tolerate the menu element being absent (No Links case).
  Route-change auto-close and focus management remain out of scope.
- **Supersedes**: none

## D52: B49 — Nav dismiss listeners rely on $effect-only SSR-safety, not a `browser` import
- **Date**: 2026-05-22
- **By**: implementer
- **Context**: B49's non-binding implementation notes (and D7) suggested guarding the
  document `pointerdown`/`keydown` listeners with `browser` from `$app/environment`.
  However `svelte-check` in this project cannot resolve `$app/environment` ("Cannot find
  module"), so importing it makes `pnpm check` fail (AC-15 requires 0 TS errors). The
  pre-existing palette `$effect` in `Nav.svelte` already accesses `localStorage`/`document`
  directly with no `browser` guard and passes `pnpm check`.
- **Decision**: Attach/detach the dismiss listeners inside a plain `$effect` (which only
  runs in the browser after hydration, never on the server) with a returned cleanup that
  removes both listeners — no `browser` import. AC-5 explicitly accepts an `$effect`
  "and/or" a `browser` flag, so the `$effect` alone satisfies SSR-safety (D7). This
  matches the established pattern in this file and keeps `pnpm check` clean.
- **Consequences**: One always-on document listener per mounted Nav; the pointer handler
  early-returns unless `menuEl?.open` and the target is outside `menuEl`, the keydown
  handler early-returns unless Escape and open. Tolerates `links` empty (`menuEl`
  undefined) without throwing. If `$app/environment` resolution is fixed project-wide
  later, a `browser` guard could be reintroduced, but it is not required.
- **Supersedes**: none

## D53: B56 — Popover is controlled/bindable and anchored to a `position:relative` parent
- **Date**: 2026-06-14
- **By**: spec-writer (B56)
- **Context**: Porting the design-system `Popover` (`Popover.jsx`) raised two API
  questions: (1) does Popover manage its own open state or is it controlled? (2) how is
  positioning anchored — built-in trigger vs. relative-parent? The reference React
  component keeps `open` in the parent `Trigger` and conditionally mounts `<Popover>`,
  positioning the panel `position:absolute` relative to a `position:relative` wrapper,
  with the trigger button as a sibling outside the panel.
- **Decision**: (1) **Controlled, bindable.** Popover takes `open = $bindable(false)` and
  an `onclose` callback; it never mutates `open` itself, only calls `onclose` on a dismiss
  request (outside `mousedown` or Escape) — identical to the existing `Modal` contract.
  This matches Svelte 5 `$bindable` idioms and keeps state ownership with the consumer.
  (2) **Anchored to the parent.** The panel renders `position:absolute` relative to its
  nearest positioned ancestor (a consumer-provided `position:relative` wrapper). Popover
  ships **no** built-in trigger and **no** `trigger` snippet — the trigger is consumer-
  provided and lives outside the panel. Dismiss listeners (document `mousedown` for
  outside-click, document `keydown` for Escape) are attached only while `open`, inside a
  single `$effect` with returned cleanup, **without** a `browser` import (per D52). Popover
  is non-modal: no `aria-modal`, no focus trap, no backdrop.
- **Consequences**: Consumers wrap the trigger + `<Popover>` in a `position:relative`
  element and own the `open` state (`bind:open` or `open` + `onclose`). Auto-positioning/
  flipping, focus management, a compound `Popover.Trigger`, and animation are out of scope
  (future items). Behaviour ACs mirror Nav/B49's dismissal stories; visual ACs are limited
  to the load-bearing anchoring + surface-token contract per D42.
- **Supersedes**: none

---

### ADR: B56 Popover — positive-control guard against a trivially-passing inside-click test

- **Date**: 2026-06-14
- **By**: test-writer (B56)
- **Context**: AC-12 ("a mousedown inside the panel does NOT call onclose") is a
  negative assertion. Against a no-op / unmounted component it passes vacuously — there
  are simply no listeners — violating the red-green requirement that every test fail when
  the feature is missing. Verified empirically: a minimal stub that ignored all props
  passed the "Keep Open On Inside Click" story while failing the other eight.
- **Decision**: The "Keep Open On Inside Click" story (Story 6) runs a **positive control**
  after the negative assertion: an OUTSIDE `mousedown` MUST call `onclose` exactly once.
  This proves the dismiss machinery is actually wired, so the "inside does not dismiss"
  assertion becomes non-trivial — a no-op component fails the positive control. Re-running
  against the stub confirmed all 9 stories then fail.
- **Consequences**: Story 6 asserts both halves of the outside/inside containment contract
  in one play function. The implementer must wire the document `mousedown` listener (not
  just avoid calling `onclose`) to make it green.
- **Supersedes**: none

## D54: B50 — StatusPill lives in `feedback/`, composes Led + Popover, owns its open state
- **Date**: 2026-06-14
- **By**: spec-writer (B50)
- **Context**: Porting the design-system `StatusPill` (`StatusPill.jsx`) — a clickable
  pill (status LED + uppercase mono label + optional `· detail` suffix) that toggles a
  detail Popover. Three questions: (1) which category does it belong to? (2) does it
  re-implement the LED/floating-panel or reuse the existing primitives? (3) who owns the
  open state? The reference `Led` and the library `Led` already cover all tones (incl.
  `cyan`) and `blink`; the reference `Popover` matches the library's controlled Popover.
- **Decision**: (1) **`feedback/`** — StatusPill is a composite that owns disclosure state
  and depends on `Popover` (which lives in `feedback/`); it sits beside Popover rather than
  in `primitives/`. Story title `Feedback/StatusPill`. (2) **Reuse `Led` + `Popover`**
  (D38) — StatusPill renders `<Led color={tone} {blink} />` (Led's prop is `color`, so
  `tone` → `color` is a 1:1 forward) and a `<Popover>` for the detail panel; no bespoke
  LED markup or floating layer. (3) **StatusPill owns `open`** in local `$state`: the
  trigger `<button>` toggles it and `Popover`'s `onclose` clears it. The Popover is gated
  on `open && children`, so a pill with no detail snippet never opens an empty panel
  (mirrors the reference `open && children`). The `ok` tone uses neutral chrome
  (`--rule-strong` border, `--ink-dim` label); non-`ok` tones colour label + border with
  `var(--<tone>)`; the LED is always tone-coloured.
- **Consequences**: No change to `Led` or `Popover` is required (the only nuance is the
  `tone`→`color` prop-name mapping, handled inside StatusPill). Disclosure dismissal
  (outside-click / Escape) is inherited from Popover and asserted at the StatusPill level.
  A bindable external `open`, a compound `StatusPill.Trigger`, and `tone="off"` in the
  variant matrix are out of scope (future items). StatusPill exports from
  `feedback/index.ts` + `src/lib/index.ts`.
- **Supersedes**: none

## D55: StatusPill tests pin label/detail via `data-part` structural hooks
- **Date**: 2026-06-14
- **By**: test-writer (B50)
- **Context**: B50's tone→colour and typography ACs (7, 9, 11, 12, 13) need to assert
  computed `color`/`font-family`/`text-transform` on the *label* span and the faint
  *detail* suffix span specifically — distinct from the trigger `<button>` and the
  composed `Led`. The reference markup nests an inner detail `<span>` inside the label
  `<span>`; a brittle `querySelector('span span')` would couple tests to nesting depth.
- **Decision**: The StatusPill stories query the label via `[data-part="label"]` and the
  detail suffix via `[data-part="detail"]`. The implementer must mark the label span with
  `data-part="label"` and the (conditional) detail suffix span with `data-part="detail"`.
  When `detail` is absent, no `[data-part="detail"]` element is rendered (asserted in the
  "Without Detail Suffix" story). The LED is still queried by its stable `.led` class
  (Led owns that), and the Popover panel by its `.popover` class (Popover owns that).
- **Consequences**: Adds two non-visual `data-part` attributes to StatusPill's internal
  markup — a documented test contract, not a styling hook. Mirrors the Modal idiom of
  querying internal parts by a stable handle. The `Cannot find module './StatusPill.svelte'`
  and downstream `implicitly has 'any'` svelte-check errors are expected red state until
  the implementer creates the component; verified they all clear once the module exists.
- **Supersedes**: none

## D56: B50 — StatusPill stops trigger `mousedown` propagation to avoid Popover self-dismiss
- **Date**: 2026-06-14
- **By**: implementer (B50), confirmed by reviewer
- **Context**: StatusPill owns its `open` state and toggles it on the trigger's `click`.
  The composed Popover dismisses on a document-level `mousedown` outside its panel (D53).
  A pointer interaction on the trigger fires `mousedown` (which Popover's document listener
  sees as "outside the panel" → `onclose` → `open=false`) *then* `click` (StatusPill toggles
  `open=true`), leaving the panel stuck open and breaking the toggle-closed behaviour (AC-16).
- **Decision**: StatusPill adds `onmousedown={(e) => e.stopPropagation()}` on the trigger so
  the trigger's own `mousedown` never reaches Popover's document dismissal listener. The
  `click` handler then cleanly toggles. Popover is NOT modified.
- **Consequences**: Genuine outside-click dismissal (mousedown on `document.body`, Story 9)
  and Escape dismissal (Story 10) still pass — only the trigger's own mousedown is shielded.
  Any future component that owns a Popover toggled from its own anchor will need the same
  guard; if this recurs, consider promoting it into Popover (an `anchorEl` it ignores).
- **Supersedes**: none

## D57: B51 — SegmentedControl lives in `forms/`, uses `radiogroup`/`radio` semantics with roving tabindex
- **Date**: 2026-06-14
- **By**: spec-writer (B51)
- **Context**: Porting the design-system `SegmentedControl` (`SegmentedControl.jsx`) — a
  horizontal row of joined buttons, exactly one active, selecting a value from a fixed
  set. The reference omits a11y entirely (bare `<button>`s with `onClick`). Two questions
  arose: (1) which category does it belong to? (2) what ARIA pattern — tablist (mirroring
  the library's `Tabs`) or radiogroup (mirroring the library's `RadioGroup`)?
- **Decision**: (1) **`forms/`** — SegmentedControl commits a *value* from a small fixed
  set, exactly like `RadioGroup` and `Select` (both in `forms/`); it does not own view
  panels. Story title `Forms/SegmentedControl`; exports added to `forms/index.ts` and
  `src/lib/index.ts`. (2) **`role="radiogroup"`** on the container + **`role="radio"` +
  `aria-checked`** on each segment, with **roving tabindex** (checked segment `tabindex=0`,
  others `-1`; first segment is the entry point when nothing is selected). Tablist
  semantics were rejected because they imply switching between visible panels, which this
  control does not do, and `radio` matches the same-category `RadioGroup` precedent. The
  container is named via a required `label` prop applied as `aria-label` (no visible
  `<legend>`). Keyboard model is **automatic activation** (Arrow/Home/End move focus AND
  select + fire `onchange`, with wrap-around) per D23. `value` is **bindable** with an
  internal committed copy, per the `Select` idiom, so the active state reflects the user's
  choice even when the caller does not feed `value` back.
- **Consequences**: The component re-uses the established RadioGroup keyboard idiom rather
  than the Tabs idiom. No visible label is rendered (out of scope; `Field` integration is
  a possible follow-up). Disabled segments, multi-select/toggle-off, manual activation,
  vertical orientation, and a compound `SegmentedControl.Item` API are out of scope.
- **Supersedes**: none

### ADR: B51 SegmentedControl — test contract hooks the implementer must honour
- **Date**: 2026-06-14
- **By**: test-writer (B51)
- **Context**: `SegmentedControl.stories.svelte` was written test-first. Most assertions
  use role-based queries (`getByRole('radiogroup' | 'radio', { name })`), which need no
  internal-structure coupling. But two facts the spec calls load-bearing are pinned by a
  stable hook rather than by role, so the implementer must render them exactly:
  (1) AC-2 queries the root via the `.segmented` class and asserts `display: inline-flex`;
  (2) the keyboard/roving-tabindex and active-colour assertions read `aria-checked` and
  `tabindex` directly off each `role="radio"` button.
- **Decision**: The stories file is the contract. To make the new tests green the
  implementer's `SegmentedControl.svelte` must render: a root carrying class **`segmented`**
  with **`role="radiogroup"`** and an `aria-label` defaulting to the `label` prop (an
  explicit `aria-label` via `...rest` must override it — assert in Story 8); one
  **`<button type="button" role="radio">`** per option with **`aria-checked`** reflecting
  selection and **roving `tabindex`** (`0` on the checked segment, or the first segment when
  unselected; `-1` elsewhere); the option's **value** (not its label) passed to `onchange`
  and to the bindable `value`; `display: inline-flex` on the root; `font-size` `11px` (md) /
  `10px` (sm); `text-transform: uppercase` + mono font on segments; active segment
  `background: var(--amber)` / `color: var(--bg)`, inactive `color: var(--ink-faint)` /
  transparent background. Keyboard model: ArrowRight/Down → next, ArrowLeft/Up → previous
  (both wrap), Home → first, End → last, each move focusing AND selecting (automatic
  activation), firing `onchange`.
- **Verification**: Confirmed red-for-the-right-reason — without the component the stories
  file fails to import (`Failed to resolve import "./SegmentedControl.svelte"`), 0 tests
  collected from it, the other 307 tests stay green. A throwaway contract-faithful stub was
  then dropped in temporarily: all 49 files / 315 tests passed (307 + 8), proving the eight
  play functions are well-formed and fail only because the component is missing. The stub
  was removed; `pnpm check` reported 0 errors with the stub present (no new type errors from
  the stories file).
- **Supersedes**: none

## D58: B52 — Gauge lives in `patterns/`, uses `role="progressbar"` as ProgressBar's radial sibling
- **Date**: 2026-06-14
- **By**: spec-writer (B52)
- **⚠️ Amended 2026-06-14 (see D71)**: the **home-category** half of this decision is
  superseded — `Gauge` now lives in `feedback/`, not `patterns/`. The `role="progressbar"`
  half stands. Sibling-implementation pointers elsewhere should read
  `src/lib/components/feedback/Gauge.svelte`.
- **Context**: `Gauge` is a new SVG radial progress dial. Two decisions needed pinning
  before test-writer: (1) its home category, and (2) its ARIA role — `meter` vs
  `progressbar`. The existing linear `ProgressBar` lives in `patterns/` and uses
  `role="progressbar"` + `aria-valuenow/min/max` + `aria-label`.
- **Decision**: `Gauge` is filed under `src/lib/components/patterns/` as the radial sibling
  of `ProgressBar`, and exported from `patterns/index.ts` + `src/lib/index.ts`. It uses
  **`role="progressbar"`** (not `meter`): the ARIA `meter` role is for a static measurement
  within a known range, whereas `progressbar` represents progress toward completion — which
  is `ProgressBar`'s established semantics. Reusing `progressbar` keeps the two siblings
  consistent for AT users and matches the existing implementation; `progressbar` also has
  broader AT support than `meter`. The root `<svg>` carries `aria-valuenow={clampedPct}`,
  `aria-valuemin=0`, `aria-valuemax=100`, and `aria-label={label ?? 'Progress'}` (the same
  default name as `ProgressBar`). Decorative usage is opt-in by the consumer passing
  `aria-hidden="true"` via `...rest` (forwarded onto the SVG), not a component-level prop.
  The root is a fixed `<svg>` — no polymorphic `as` prop (polymorphism N/A for an SVG).
  `tone` is an open `string` token name rendered as `stroke="var(--{tone})"`; `track` is a
  full colour string defaulting to `var(--rule-strong)`.
- **Consequences**: Gauge geometry (`r`, `c`, `stroke-dasharray`) is computed and therefore
  testable, so B52 runs the full test-writer → implementer → reviewer pipeline with
  play-function assertions (NOT the D42 visual-only track). The `--{tone}` progress stroke
  is applied as a computed inline attribute (the one unavoidable computed-value attribute);
  all other styling is scoped CSS with tokens only.
- **Supersedes**: none

## D59: B52 — Gauge tests pin the two circles via `data-part="track"`/`data-part="arc"`
- **Date**: 2026-06-14
- **By**: test-writer (B52)
- **Context**: The Gauge stories must distinguish the two `<circle>` elements — the
  background track (asserted against the `track` prop / `--rule-strong`) and the progress
  arc (asserted against `var(--{tone})` and the computed `stroke-dasharray`). Relying on
  DOM order (`querySelectorAll('circle')[0]` vs `[1]`) is brittle and couples tests to
  render order. A stable structural hook is needed so colour/dasharray assertions target
  the right circle.
- **Decision**: The implementer MUST render `data-part="track"` on the **first** (background)
  circle and `data-part="arc"` on the **second** (progress) circle of `Gauge.svelte`. The
  stories query `[data-part="track"]` / `[data-part="arc"]` for per-circle assertions, and
  also assert order (`circles[0] === track`, `circles[1] === arc`) in the Default Geometry
  story so the order contract stays pinned too. These `data-part` attributes are inert
  structural hooks (no styling/behaviour), consistent with the `data-part` convention from
  D55 (StatusPill). OQ-1 resolved empirically: SVG `stroke` resolves via the **foreground**
  paint channel, so stories use `resolveTokenFgColor` (not `resolveTokenColor`) for all
  stroke-colour assertions.
- **Consequences**: `Gauge.svelte` must carry `data-part="track"`/`data-part="arc"` or the
  per-circle colour/dasharray assertions fail. The exact `stroke-dasharray` string is
  asserted from the spec formula `` `${(clamp(pct,0,100)/100)*c} ${c}` `` with
  `c = 2π·((size-width-3)/2)` — the implementer must build the attribute with the identical
  template so the rendered string matches byte-for-byte.
- **Supersedes**: none

## D60: B53 — ProportionBar lives in `patterns/`, uses `role="img"` + legend (not `progressbar`)
- **Date**: 2026-06-14
- **By**: spec-writer (B53)
- **⚠️ Amended 2026-06-14 (see [D72](#d72-proportionbar--comparebars-move-to-feedback-story-lightening-pass-roles-unchanged))**: the **home-category** half is superseded —
  `ProportionBar` now lives in `feedback/`, not `patterns/`; story title is
  `Feedback/ProportionBar`. The `role="img"` + legend + `data-part` + geometry decisions all
  stand.
- **Context**: Porting the design-system `ProportionBar` — a horizontal stacked share bar
  (part-to-whole) whose segment widths are computed from values, plus a per-segment
  legend. Two decisions needed pinning before test-writer: (1) its home category, and (2)
  its ARIA role. Its data-viz siblings are `Gauge` (radial, `role="progressbar"`, D58) and
  the linear `ProgressBar` (`role="progressbar"`), both in `patterns/`.
- **Decision**: (1) **`patterns/`** — ProportionBar files under
  `src/lib/components/patterns/` beside `ProgressBar`/`Gauge`, exported from
  `patterns/index.ts` + `src/lib/index.ts`; story title `Patterns/ProportionBar`.
  (2) **`role="img"` + `aria-label={label ?? 'Proportion'}`** on the root `<svg>` — NOT
  `progressbar`/`meter`. A stacked share bar is a *pictorial summary* of a composition,
  not progress toward completion (ProgressBar/Gauge) nor a single measurement (meter), so
  there is no single `aria-valuenow`. The bar is announced as one named image; the
  per-segment breakdown is exposed as real text via a sibling `<ul>` legend (label +
  optional valueLabel), which is the accessible complement to the image summary and is
  never `aria-hidden`. (3) **No polymorphic `as`** (root is intrinsically an `<svg>`);
  `...rest` (incl. `SVGAttributes`) forwards onto the root `<svg>`, enabling a decorative
  fallback (`aria-hidden="true"`). Stateless and SSR-safe (no `$effect`, no browser
  globals). The component is geometry-computing → **full pipeline** (test-writer →
  implementer → reviewer), NOT the D42 visual-only track.
- **Decision (test contract)**: rects/legend parts carry stable `data-part` hooks
  (`segment`, `swatch`, `legend-label`, `value-label`, `root`) since `<rect>`/`<span>`
  have no accessible role — mirrors the `data-part` convention from D55/D59. The 2px
  inter-segment gap is carved from each rect's right edge (`width = w − gap`, last segment
  no gap) while the running `x` offset accumulates the **un-gapped** `w(i)`; `total = sum
  of clamped(value) || 1` (zero-total → fallback 1, no division-by-zero); negative values
  clamp to 0. Canonical numeric example 42/28/18/12 → widths `[418,278,178,120]`, x
  `[0,420,700,880]`.
- **Consequences**: The implementer must render `role="img"`, the legend `<ul>`, and the
  `data-part` hooks exactly. The only inline styling is the caller-supplied per-segment
  `color` (rect `fill` + swatch `background`); all other styling is scoped CSS with tokens
  (D45). Tooltips/interactivity, animation, auto-formatted value labels, and vertical
  orientation are out of scope (future items).
- **Supersedes**: none
- **Test-writer note (2026-06-14)**: `ProportionBar.stories.svelte` adopts the D60
  `data-part` contract verbatim — no new hooks introduced. The implementer MUST render:
  `[data-part="root"]` wrapper (`<svg>` then `<ul>` as children), `<rect data-part="segment">`
  per segment in source order, and per legend `<li>` a `[data-part="swatch"]`,
  `[data-part="legend-label"]`, and (only when `valueLabel` set) `[data-part="value-label"]`,
  in that order. Label is uppercase mono `--ink-faint`; the `<svg>` carries scoped
  `border 1px var(--rule)` + `background var(--bg-sunken)` + `display:block`. The spec's
  8-story plan is realised as **9** stories: the "Labelled" story is split into "Labelled"
  (custom `label`) and "Default Label" (asserts the `'Proportion'` default) to cover both
  branches of AC 17 with `getByRole('img', { name })`.

## D61: B54 — CompareBars lives in `patterns/`; per-row `role="img"` + outer `role="group"`; over/under not colour-only
- **Date**: 2026-06-14
- **By**: spec-writer (B54)
- **⚠️ Amended 2026-06-14 (see [D72](#d72-proportionbar--comparebars-move-to-feedback-story-lightening-pass-roles-unchanged))**: the **home-category** half is superseded —
  `CompareBars` now lives in `feedback/`, not `patterns/`; story title is
  `Feedback/CompareBars`. The per-row `role="img"`, outer `role="group"`, colour-plus-text
  over/under, and `data-part` decisions all stand.
- **Context**: Porting the design-system `CompareBars` — a stack of target-vs-actual rows
  (each row: an uppercase mono label, a track holding a ghost target fill under an actual
  fill, and a value caption). Bar widths are computed from `value`/`target`/`max`. Two
  decisions needed pinning before test-writer: (1) home category, and (2) the ARIA model
  for a multi-row chart, given the over/under state is expressed visually as a
  `--danger`/`--ok` (and `--danger`/`--ink-faint`) colour shift, which alone would
  violate WCAG 1.4.1 (Use of Colour).
- **Decision**: (1) **`patterns/`** — CompareBars files under
  `src/lib/components/patterns/` beside `ProgressBar`/`Gauge`/`ProportionBar`, exported
  from `patterns/index.ts` + `src/lib/index.ts`; story title `Patterns/CompareBars`.
  (2) **Per-row `role="img"`** with a summarizing `aria-label`
  (`` `${label}: ${value} of ${target}, ${over ? 'over target' : 'within target'}` ``) on
  each `[data-part="row"]`, and an outer **`role="group"`** with
  `aria-label={label ?? 'Comparison'}` on the root. A multi-row comparison chart is a set
  of small pictorial summaries, not progress toward completion (so not `progressbar`,
  unlike Gauge/ProgressBar) and not one composite share image (unlike ProportionBar's
  single `role="img"`). Exposing each row's label/value/target/over-state as text in the
  `aria-label` makes the over/under distinction available in a non-colour channel — and
  the visible `valueLabel` caption (e.g. `€180 / 140`) carries both numbers as text too —
  so the `--danger`/`--ok` colour shift is redundant reinforcement, satisfying WCAG 1.4.1.
  (3) Unlike Gauge/ProportionBar (intrinsic `<svg>` roots), CompareBars' root is a block
  element, so it **does** offer a polymorphic `as` prop (default `'div'`) with `...rest`
  forwarding. Geometry is computed → **full pipeline** (test-writer → implementer →
  reviewer) with play-function assertions, NOT the D42 visual-only track. The only dynamic
  inline values are the two fills' `width: <n>%` strings; all other styling is scoped CSS
  with tokens (D45). `max = Math.max(1, ...targets, ...values)` guards divide-by-zero;
  `targetW = (target/max)*100`, `actualW = min(100, (value/max)*100)`.
- **Consequences**: The implementer must render the `data-part` hooks (`root`, `row`,
  `label`, `track`, `target-fill`, `actual-fill`, `value-label`), the per-row `role="img"`
  aria-labels, and the outer `role="group"` exactly. If a future review prefers list
  semantics (`role="list"`/`listitem`) it can change without an API break. Tooltips,
  width animation, value-label formatting, and a compound `CompareBars.Row` API are out of
  scope.
- **Supersedes**: none

## D62: B55 — Pager lives in `navigation/`, uses native `<button>` + `<nav>` landmark + `aria-live` label
- **Date**: 2026-06-14
- **By**: spec-writer (B55)
- **Context**: Porting the design-system `Pager` (`Pager.jsx`) — a controlled
  prev / label / next stepper (two arrow `<button>`s flanking a centered uppercase mono
  label, arrows disabling at range edges). Three decisions needed pinning before
  test-writer: (1) home category, (2) native `<button>` vs the `Button` primitive for the
  bespoke arrows, and (3) the a11y model, given the glyphs `‹`/`›` carry no accessible
  name and the label changes after each click.
- **Decision**: (1) **`navigation/`** — Pager is a pagination control; it files under
  `src/lib/components/navigation/` beside `Nav`/`Breadcrumb`, exported from
  `navigation/index.ts` + `src/lib/index.ts`; story title `Navigation/Pager`. (2) **Native
  `<button>`, not `Button`** — the arrow styling is bespoke (`6px 12px` padding, mono
  `14px`, `--ink-dim` enabled / `--rule-strong` disabled, `cursor: not-allowed`) and
  matches none of `Button`'s six variants; forcing `Button` would mean fighting its
  variant defaults. This is an accepted narrow exception to **D38**, on the same footing
  as D49 (ProductCard plain `<p>`) and D54 (StatusPill native trigger). (3) **A11y**: root
  is a **`<nav>` landmark** with `aria-label` (default `'Pagination'`, overridable via
  `...rest`); each arrow gets an explicit accessible name via `prevLabel`/`nextLabel`
  props (`aria-label`, defaults `'Previous'`/`'Next'`) because the glyphs are
  non-readable; the label `<span>` is an **`aria-live="polite"`** region so the new page
  label is announced after a click. Disabled arrows use the **native `disabled`**
  attribute (removes them from tab order and suppresses the callback). Pager is
  controlled and stateless (no `$state`/`$effect`/browser globals → SSR-safe). `onPrev`/
  `onNext` are optional (a disabled-edge pager needs no callback).
- **Consequences**: Behaviour + a11y ACs run the full test-writer → implementer →
  reviewer pipeline with play-function assertions; load-bearing visual tokens
  (`--rule-strong` border, `--bg-rail` bg, `--ink-dim`/`--rule-strong` arrow colours,
  `--ink` label) are also asserted (the design's defining surface). CSS is scoped with
  native nesting (D45) and references **only** tokens that exist in `tokens.css`; the
  micro font-sizes (`14px`/`12px`), paddings (`6px 12px`/`0 10px`), `letter-spacing
  0.08em`, and `min-width` are literal px — there is no matching token, and the house
  convention permits literal px for mono micro-labels (StatusPill `11px`, Breadcrumb
  `11px`). Explicitly do NOT invent tokens (regression guard for the earlier `--u1` bug).
  Numbered page buttons, first/last jump buttons, and a compound API are out of scope.
- **Supersedes**: none

## D63: B55 — Pager label span carries `data-part="label"` as the test/styling hook
- **Date**: 2026-06-14
- **By**: test-writer (B55)
- **Context**: The Pager play functions must target the centered label `<span>` to
  assert its text, `aria-live="polite"`, typography tokens, and `min-width`. Arrow
  buttons are reachable by `getByRole('button', { name })` and the root by
  `getByRole('navigation', { name })`, but the label span has no role and no accessible
  name of its own, so it needs a stable, structural selector that survives refactors.
- **Decision**: The label `<span>` carries **`data-part="label"`**. Tests select it via
  `canvasElement.querySelector('[data-part="label"]')`. The implementer **must** put
  `data-part="label"` on the label span. This mirrors the house `data-part` convention
  used elsewhere for non-role-bearing internal elements.
- **Consequences**: A small, stable contract hook the implementer honours. No new role
  or ARIA semantics are implied by `data-part` (it is a data attribute only). If the
  implementer later gives the label a role/name, the hook can be revisited.
- **Supersedes**: none

## D64: B57 — Inbox lives in `feedback/`, composes Led + Popover (StatusPill shape), owns open state; unread surfaced as text
- **Date**: 2026-06-14
- **By**: spec-writer (B57)
- **Context**: Porting the design-system `Inbox` (`Inbox.jsx`) — a 34×34 bell button with
  an unread-count badge that toggles a right-aligned `Popover` containing a header
  ("NOTIFICATIONS" + a conditional "Mark all read") and a scrollable list of notification
  rows (each: `Led` + title + time + body). It is the most composite component in this
  batch but is structurally the **same shape as `StatusPill`** (D54/D56). Decisions needed
  before test-writer: (1) home category, (2) reuse vs re-implement Led/Popover, (3) open-
  state ownership, (4) how to keep the unread distinction accessible given it is otherwise
  conveyed by glyph colour, badge, LED colour, font-weight, and row background — all of
  which would violate WCAG 1.4.1 if used alone.
- **Decision**: (1) **`feedback/`** beside `StatusPill`/`Popover`; story title
  `Feedback/Inbox`; exports added to `feedback/index.ts` + `src/lib/index.ts`.
  (2) **Reuse `Led` + `Popover`** (D38) — rows render `<Led color={item.tone} blink={...} />`
  (1:1 `tone`→`color`); the panel is a `<Popover align="right" width={320}>`; no bespoke
  LED markup or floating layer. The bell trigger and the row/mark-all buttons are bespoke
  native `<button>`s (none of `Button`'s six variants match) — a narrow D38 exception on
  the same footing as D54/D63. (3) **Inbox owns `open`** in local `$state`: the bell toggles
  it, `Popover`'s `onclose` clears it; the trigger carries the **D56 `onmousedown`
  stopPropagation guard** so its own mousedown is not seen by Popover's document dismissal
  listener (without it toggle-closed breaks). (4) **Unread is surfaced as text**, not by
  colour/weight/badge alone: the bell `aria-label` is `` `${label}, ${unread} unread` ``
  (e.g. `"Notifications, 2 unread"`) when `unread > 0`, just `label` otherwise; each unread
  row's button accessible name includes the word `"unread"` (implementer's choice: a
  visually-hidden span via the D29 clip pattern, or an `aria-label` on the row button).
  This satisfies WCAG 1.4.1. Geometry-/state-computing → **full pipeline** (test-writer →
  implementer → reviewer) with play-function assertions, NOT the D42 visual-only track.
- **Decision (test contract)**: non-role-bearing internals carry `data-part` hooks
  (D55/D59/D60/D63): `glyph`, `badge` (absent when `unread === 0`), `list`, `row`, `title`,
  `header-label`. The bell/rows/mark-all are reached by `getByRole('button', { name })`;
  the panel by `.popover`; the LED by `.led`/`led-{tone}`/`.blink`. All styling uses only
  existing tokens (`--rule-strong`, `--bg-rail`, `--amber`, `--ink-dim`, `--bg`, `--rule`,
  `--ink-faint`, `--ink`, `--mono`); the micro font-sizes (9/10/11/12/13/15px) and badge
  geometry (15/15/8/−5px) are literal px — do NOT invent tokens (D62).
- **Consequences**: No change to `Led` or `Popover` is required. An externally bindable
  `open`, a compound `Inbox.Item`/`Inbox.Header` API, grouping/pagination, empty-state
  messaging, list keyboard navigation, and animation are out of scope (future items).
- **Supersedes**: none

## D65: B58 — AppShell responsive switch via CSS container queries; lives in `navigation/`
- **Date**: 2026-06-14
- **By**: spec-writer (B58)
- **Context**: Porting the design-system `AppShell` (`AppShell.jsx`) — a full-height
  responsive frame that shows a 212px desktop sidebar **rail** at ≥760px and a bottom
  **tab bar** below 760px, with rail/tab NavItems, a sticky top bar, and a scrollable
  `<main>`. Two decisions needed pinning before test-writer: (1) how to implement the
  rail↔tab-bar responsive switch SSR-safely AND testably, and (2) the home category.
- **Decision (responsive strategy)**: **CSS-only container queries**, not the reference's
  `matchMedia` JS hook and not viewport `@media`. The AppShell root carries
  `container-type: inline-size`; both navs render in the DOM and a
  `@container (min-width: 760px)` rule toggles which layout is visible (desktop rail vs
  mobile tab bar), with the hidden nav set `display:none` **and** `aria-hidden="true"`
  (and removed from tab order) so exactly one nav is exposed to AT at a time.
  - *Why not matchMedia (option B):* it SSR-renders a default layout then re-structures on
    hydration (flash risk), and forces the test to drive `matchMedia` — fragile.
  - *Why container queries over viewport `@media` (plain option A):* a Storybook play
    function cannot reliably change the browser **viewport**, so viewport `@media` can't be
    asserted at two widths in one run. A **container** query responds to a wrapper width the
    play function sets directly — the exact already-proven pattern in `Container.svelte` +
    `Grid.collapse.stories.svelte`. This makes BOTH layouts deterministically testable
    (`getComputedStyle(aside).display` / `tabNav.display` at a fixed wrapper width) and keeps
    the frame SSR-safe with no hydration flash and no JS.
  - Breakpoint: **760px** (matches the reference `(min-width: 760px)`).
- **Decision (home category)**: **`navigation/`** (beside `Nav`/`Breadcrumb`/`Pager`).
  Though it is a layout frame, its public API (`nav`, `current`, `onNavigate`, rail/tab
  NavItems, `aria-current`) and behaviour are navigation concerns, it composes the
  nav-centric `Led` primitive (D38), and it shares the responsive-nav precedent with
  `Nav.svelte`. Exports added to `navigation/index.ts` + `src/lib/index.ts`.
- **Decision (a11y + API)**: `<main>` landmark for content; two `<nav>` landmarks (one
  hidden per width via `aria-hidden`); rail/tab items are real `<button>`s with their
  `label` as accessible name; active item carries `aria-current="page"`. Slots
  `brand`/`topLeft`/`topRight`/`footer` are single `string | Snippet` props (D43); the tab
  NavItem reuses `Led` (`color="amber"` active / `"off"` inactive) rather than re-implementing
  the dot (D38). AppShell is **controlled/stateless** for navigation (consumer owns
  `current`/`onNavigate`). Geometry/behaviour-computing → **full pipeline** (test-writer →
  implementer → reviewer), NOT the D42 visual-only track.
- **Tokens**: only existing tokens (`--bg`, `--bg-rail`, `--ink-dim`, `--ink-faint`,
  `--amber`, `--rule`, `--mono`, plus the `Led` tones); literal px for structural micro
  sizes (`212`/`22`/`16`/`7`/`2px`, the `760px` breakpoint, paddings). Do NOT invent tokens
  (D62). All CSS scoped, native nesting (D45), `@container` not `@media`.
- **Consequences**: The frame works identically on SSR-rendered HTML (no hydration
  restructure). The implementer must set `container-type: inline-size` on the root and use
  `@container (min-width: 760px)` for the switch; the test-writer wraps `<AppShell>` in a
  width-controlled element to assert each layout. Collapsible/resizable rail, drawer
  overlays, arrow-key roving between nav items, route integration, and animated
  rail↔tab transitions are out of scope (future items).
- **Supersedes**: none

## D66: B58 — AppShell tests pin non-role internals via `data-part` hooks
- **Date**: 2026-06-14
- **By**: test-writer (B58)
- **Context**: Many AppShell internals have no accessible role/name handle, so the
  stories cannot select them by role. Consistent with the house `data-part` convention
  (D55/D59/D63), the test-writer pins them with inert `data-part` hooks. This locks the
  test/implementer contract before `AppShell.svelte` exists.
- **Decision (test contract)**: `AppShell.svelte` MUST render these `data-part` hooks so
  `AppShell.stories.svelte` resolves; they are data attributes only (no styling/ARIA
  meaning implied):
  - **`[data-part="tab-nav"]`** on the mobile bottom tab `<nav>` (the rail `<aside>` is
    selected via `aside`; the rail `<nav>` via `aside nav`).
  - **`[data-part="brand"]`** on the rail brand block (first rail region, bottom rule).
  - **`[data-part="top-bar"]`** on the sticky top bar (shared by both layouts).
  - **`[data-part="footer"]`** on the rail footer region — rendered **only** when the
    `footer` prop is provided (absence asserted in the Footer story).
  - **`[data-part="rail-badge"]`** on the desktop rail NavItem badge pill — present only
    when that item has a `badge`.
  - **`[data-part="tab-bar"]`** on each mobile tab NavItem's top active-indicator bar
    (amber when active, transparent when inactive — present on every tab item).
  - **`[data-part="tab-label"]`** on each mobile tab NavItem's label span.
  - **`[data-part="tab-badge"]`** on the mobile tab NavItem badge dot — present only when
    that item has a `badge`.
- **Other contract points the implementer must honour for the stories to pass**: rail and
  tab NavItems are real `<button>`s with `label` as accessible name; the active item
  carries `aria-current="page"` (inactive items omit the attribute); the tab NavItem's
  status dot is a `Led` (class `led-amber` when active / `led-off` when inactive);
  badge pills/dots are decorative (do not contribute to the button's accessible name);
  the hidden nav at a given width is `display:none` **and** `aria-hidden="true"` (AC-23);
  each `<nav>` has a non-empty `aria-label`; `<main>` is a landmark with
  `overflow-y: auto`; the root carries `container-type: inline-size`; the desktop frame
  resolves to `height: 100%` (the wrapper sets the fixed height) — tests accept `100%`,
  `100vh`, or the resolved wrapper height.
- **Consequences**: `AppShell.svelte` must render all hooks above or the stories fail at
  query time. No `data-part` is invented for elements that already have a role/name.
- **Supersedes**: none

## D67: B58 — AppShell mirrors CSS layout state onto `aria-hidden` via a small `$effect`
- **Date**: 2026-06-14
- **By**: implementer (B58)
- **Context**: D65 mandates a CSS-only container-query switch (rail ≥760px / tab bar
  <760px). AC-23 additionally requires the *currently hidden* nav to carry a literal
  `aria-hidden="true"` attribute, while the *visible* nav must NOT be `aria-hidden` (else
  Testing Library `getByRole('button')` excludes its buttons and AC-9/AC-14/navigate ACs
  fail). CSS cannot toggle an HTML attribute, and a single static `aria-hidden` cannot be
  per-width-correct for both navs.
- **Decision**: Keep CSS as the sole owner of *visibility* (`display`), and add a minimal
  SSR-safe `$effect` that mirrors the CSS-decided layout onto `aria-hidden`. The effect
  reads the root's `clientWidth` against the 760px breakpoint (exact complement of the
  `@container` rule) and sets `aria-hidden` on the rail `<nav>` (`false` ≥760px) and the
  tab `<nav data-part="tab-nav">` (`true` ≥760px), re-running via a `ResizeObserver` on the
  root. No `matchMedia`, no `$app/environment` (D52), no layout restructuring — the effect
  only annotates a11y state. Navs render statically `aria-hidden="true"` so SSR/no-JS
  output still exposes at most one nav; the effect corrects to the live width on mount.
- **Why width-derived, not `getComputedStyle(display)`**: reading each nav's computed
  `display` at mount raced the container-query resolution (transiently wrote
  `aria-hidden="false"` on the desktop tab nav). Deriving both navs from the single root
  width guarantees they are exact complements (never both/neither hidden) and is stable at
  first paint.
- **Consequences**: D65 stays accurate — CSS still owns the visible/hidden switch; the JS
  is a thin a11y mirror, not a responsiveness mechanism. If the breakpoint changes, update
  both the `@container (min-width: 760px)` rule and the `BREAKPOINT` constant together.
- **Supersedes**: none

## D68: B59 — Accordion sticky headers via a context-backed offset registry; scope = sticky only
- **Date**: 2026-06-14
- **By**: spec-writer (B59)
- **Context**: B59 folds the design-system "sticky sections" behaviour into the **existing**
  `Accordion`/`AccordionItem` as an opt-in `sticky` prop (not a new component). The React
  reference computes, for each header, a `top` offset (cumulative height of headers above),
  a `bottom` offset (cumulative height below), and a tiered `z-index = 10 + (n - i)`, so a
  tall open list tiles its headers into a top stack + bottom stack instead of overlapping.
  Heights are measured live (ResizeObserver) with a `fallbackHeaderHeight` (46) before
  measurement. Two problems had to be reconciled: (1) the existing Accordion is a
  **composition** pattern — items are opaque snippet children and the wrapper cannot
  enumerate/measure them; (2) SSR-safety forbids `$app/environment` (D52) and any DOM access
  in the render path.
- **Decision (measurement / offset model)**: `Accordion` owns a reactive **registry** in
  `$state` and provides it via `setContext('dxl-accordion-sticky')` **only when `sticky`**
  (null otherwise). Each `AccordionItem` registers in DOM order, `bind:this` on its
  `<summary>`, and inside a single `$effect` (browser-only, no `browser` import per D52)
  reads `offsetHeight` into the registry and observes the element with a `ResizeObserver`
  (cleanup disconnects + deregisters). The registry `$derived`-exposes `topOffset(i)`,
  `bottomOffset(i)` (cumulative sums of `height(k)` or `fallbackHeaderHeight`), and
  `zIndex(i) = 10 + (n - i)`. The item applies `data-sticky="true"` + inline
  `style="top:…px;bottom:…px;z-index:…"` to its `<summary>`; `position: sticky` and the
  sticky surface/border tokens (`--bg-sunken` bg, `--rule-strong` top+bottom borders) live
  in **scoped CSS** keyed on `[data-sticky="true"]` (native nesting, D45). Only the numeric
  offsets are inline. Non-sticky mode emits no `data-sticky` and no inline offsets → byte-
  identical to today (zero regression). Open/close stays browser-owned (D16); sticky is
  purely visual — no ARIA change.
- **Decision (scope / companion props)**: Adopt **`sticky?: boolean`** (default `false`) and
  **`fallbackHeaderHeight?: number`** (default `46`) on `Accordion` only. Do **not** port
  the reference's `multiple`, `controlled`/`openIds`/`onToggle`, `defaultOpenIds`, or
  `flush`: native `<details>` already gives independent multi-open, controlled state is out
  of scope per B10/D16, and `flush` (zero body padding) is not needed for `position: sticky`
  to work. Only existing tokens are used (D62) — `--bg-sunken` and `--rule-strong` already
  exist in `tokens.css`.
- **Consequences**: `AccordionItem`'s public props are unchanged; it gains internal
  context-consumption + an `$effect`. `Accordion` gains the registry/context. The sticky
  stories must wrap the Accordion in a fixed-height `overflow:auto` scroll container (sticky
  breaks under `overflow:hidden`). Offset assertions parse the inline `style` with ±1px
  tolerance because live measurement may replace fallback heights (OQ-1). Dynamic
  reordering of items after mount is not exercised (OQ-2).
- **Supersedes**: none

## D69: Sticky-offset tests assert the cumulative-sum relationship from live heights (OQ-1)
- **Date**: 2026-06-14
- **By**: test-writer (B59)
- **Context**: B59 spec OQ-1 flags that in the Vitest/Playwright browser the
  ResizeObserver measurement may settle before a play function asserts, replacing the
  `fallbackHeaderHeight` (46/60) baseline with measured `<summary>` heights. Hard-coding
  `0/46/92` would be brittle.
- **Decision**: The `Accordion.sticky.stories.svelte` play functions read each summary's
  live `offsetHeight` and assert the **contract relationship** — `top(i) = Σ height(k)` for
  `k < i`, `bottom(i) = Σ height(k)` for `k > i` — with ±1px tolerance, regardless of whether
  the height is the fallback or a measured value. They additionally assert measurement-
  independent invariants: `top(0) === 0`, `bottom(n-1) === 0`, top offsets strictly
  increasing, bottom offsets strictly decreasing, and exact `z-index = 10 + (n - i)`
  (`13/12/11`). The "Custom Fallback Height" story asserts the per-header step equals `60`
  when the rendered header height has not diverged from the fallback, else the measured
  first-header height — proving `fallbackHeaderHeight` feeds the arithmetic.
- **Consequences**: Tests are robust to measurement timing. The implementer must emit
  numeric `top`/`bottom`/`z-index` in the inline `style` (parsed via `parseFloat(style.top)`)
  and `data-sticky="true"` on each sticky `<summary>`; only the numeric offsets are inline,
  the sticky surface/borders come from scoped CSS (D68).
- **Supersedes**: none

## D70: B60 — ProgressBar over-budget is opt-in via `overflow`; aria-valuenow stays capped at 100
- **Date**: 2026-06-14
- **By**: spec-writer (B60)
- **Context**: B60 ports the design-system "over-budget" progress state to the existing
  linear `ProgressBar`. The design's React reference exposes `pct` (0–120) and derives
  `over = pct > 100`, switching the fill to `--danger`, clamping width at 100%, adding a 3px
  `--danger` right-edge notch, and showing the real rounded percent in `--danger`. The
  existing Svelte `ProgressBar` uses a different, clamped `value` (0–100) API, and an
  existing story (`Clamped at 100`, `value: 150`) asserts `aria-valuenow="100"` and readout
  `"100%"` with no notch. Auto-triggering over-budget on `value > 100` would regress that
  story and silently change every consumer passing values above 100.
- **Decision**: (1) **Keep the `value` (0–100) API** — do NOT adopt `pct` or `value`/`max`.
  Over-budget is opt-in behind a new **`overflow?: boolean`** prop (default `false`).
  `overflow=false` is byte-for-byte the current behaviour. The "over" state is **derived**
  (`overflow === true && value > 100`), not a second prop. When over: fill `background`
  becomes `var(--danger)` overriding `color`; fill `width` clamps at `100%`; a notch
  (`position:absolute; top:-1px; bottom:-1px; right:0; width:3px; background:var(--danger)`,
  queryable via `data-part="notch"` per D59) is rendered; the readout shows
  `Math.round(value)%` (may exceed 100) in `--danger`. At/below 100 with `overflow=true` the
  bar is tone-styled with no notch. (2) **Aria stays capped**: `aria-valuemax=100` and
  `aria-valuenow` is the 0–100-clamped value even when over-budget, consistent with the
  Gauge sibling (D58) — ARIA forbids `aria-valuenow > aria-valuemax`. The over-budget
  magnitude is conveyed visually (danger fill + notch) and by the **visible** readout text;
  the label row stays `aria-hidden="true"` to avoid double announcement. (3) Only existing
  tokens (`--danger`/`--ok`/`--amber`/`--bg-sunken`/`--rule`/`--ink-faint`); notch geometry
  and `height:5px` are literal micro px (D62). Scoped CSS, native nesting (D45).
- **Consequences**: The seven existing stories pass unchanged (no `overflow` ⇒ no behaviour
  change). Four new stories cover normal/full/over-budget plus a default-unchanged
  regression. Tests assert the fill clamp via the inline `style.width` string (`"100%"`),
  not fractional px, and resolve colours via `resolveTokenColor` (fill/notch background) /
  `resolveTokenFgColor` (readout text). The `No Inline Width Style` story requires the root
  to keep no inline `style=` — new markup must stay on inner elements. `showPct` from the
  React reference is NOT ported (readout shows when `label` is present, per existing
  behaviour). Spec: `wiki/specs/B60-progressbar-states.md`.
- **Supersedes**: none

## D71: Gauge moves to `feedback/` (story-lightening pass); ProgressBar stays in `patterns/`
- **Date**: 2026-06-14
- **By**: top-level session (story-lightening pass, user-directed)
- **Context**: While lightening Storybook stories component-by-component, the user judged
  that `Gauge` "doesn't really belong in patterns, feedback is more aligned". D58 had filed
  it under `patterns/` as `ProgressBar`'s radial sibling. A gauge surfaces live status to the
  reader — the same job as `StatusPill`, `Alert`, and the toasts that already live in
  `feedback/` — so category-by-role reads truer than category-by-shape-sibling.
- **Decision**: Move `Gauge.svelte` + `Gauge.stories.svelte` (via `git mv`) from
  `src/lib/components/patterns/` to `src/lib/components/feedback/`. Story `title` becomes
  `Feedback/Gauge`. Export moves from `patterns/index.ts` to `feedback/index.ts`; the
  `src/lib/index.ts` barrel moves `Gauge` from the patterns line to the feedback line.
  `ProgressBar` stays in `patterns/` — the two siblings now intentionally live in different
  categories (component identity follows what it communicates, not its rendering primitive).
  No component-code change: the `{pct}%` caption the design shows below the dial stays
  **demo scaffolding in the story** (`.cell` composition), never inside `Gauge` (B52
  out-of-scope, unchanged). Stories consolidated 11 → 3 (Tones / Sizes & geometry /
  Accessibility) per `stories-guide.md` → *Consolidating stories*; all 17 ACs still covered.
- **Consequences**: Amends D58's home-category half (role decision stands). Sibling pointers
  in B53/B54/D60/D61 that reference `patterns/Gauge.svelte` now point to the moved file —
  paths corrected where load-bearing. Suite stays green (342 tests); the test count drops
  because of the story consolidation, not lost coverage.
- **Supersedes**: D58 (home-category half only)

## D72: ProportionBar + CompareBars move to `feedback/` (story-lightening pass); roles unchanged
- **Date**: 2026-06-14
- **By**: top-level session (story-lightening pass, user-directed)
- **Context**: Continuing the [D71](#d71-gauge-moves-to-feedback-story-lightening-pass-progressbar-stays-in-patterns) pass, the user judged the two remaining data-viz
  siblings — `ProportionBar` (D60) and `CompareBars` (D61) — also belong in `feedback/`
  rather than `patterns/`: like `Gauge`, they surface live status/figures to the reader, the
  same job as the `StatusPill`/`Alert`/toasts already in `feedback/`. Category-by-role reads
  truer than category-by-shape-sibling. `ProgressBar` stays in `patterns/` (it composes into
  layouts more than it reports a live figure on its own).
- **Decision**: `git mv` `ProportionBar.svelte` + `.stories.svelte` and `CompareBars.svelte`
  + `.stories.svelte` from `src/lib/components/patterns/` to `src/lib/components/feedback/`.
  Story titles become `Feedback/ProportionBar` and `Feedback/CompareBars`. Exports move from
  `patterns/index.ts` to `feedback/index.ts`; the `src/lib/index.ts` barrel moves both names
  onto the feedback line. **No component-code change** — only file location, story `title`,
  and exports. Stories consolidated per `stories-guide.md` → *Consolidating stories*:
  ProportionBar 9 → 3 (Four Segments / Geometry & edges / Accessibility), CompareBars 6 → 3
  (Budget / Edges & clamping / Labelled section); all ACs still covered, AC-reference comments
  dropped in favour of behaviour-describing prose.
- **Consequences**: Amends the **home-category half** of D60 and D61 (their `role="img"`,
  `data-part`, and geometry decisions all stand). `patterns/index.ts` no longer exports either
  component; `feedback/` now holds the whole `Gauge`/`ProportionBar`/`CompareBars` data-viz
  trio. Spec pages B53/B54 carry amendment notes. Suite stays green; story count drops from
  consolidation, not lost coverage.
- **Supersedes**: D60 and D61 (home-category half only)

## D73: AppShell design-system alignment pass (visual-only)
- **Date**: 2026-06-14
- **By**: top-level session (design-alignment pass, user-directed — "check the appshell with the design")
- **Context**: `AppShell.svelte` (B58) had drifted from its design reference
  (`_design-refs/B58/AppShell.jsx`) in fine typography and chrome: rail/tab labels lacked the
  `0.08em` mono tracking used elsewhere, the rail count badge rendered as a sharp `--radius`
  square rather than a rounded count pill, the tab active indicator was top-left anchored
  rather than centred, the tab badge was a flat in-flow dot with no glow, and the desktop top
  bar gutter was tight. None of this is covered by the B58 ACs (which assert structure + token
  colours, not letter-spacing, font-size, padding, indicator centring, or badge shape).
- **Decision**: Tighten the CSS to match the reference, AC contract untouched:
  - `letter-spacing: 0.08em` on `.rail-item` and `.tab-label`; `.tab-label` font-size 12 → 10px.
  - `.rail-badge` → rounded count pill: `border-radius: 8px` (deliberately **not** `--radius`,
    matching the Inbox count badge), `font-family: var(--mono)`, `font-size: 10px`, `padding: 0 4px`.
  - `.tab-bar-indicator` centred: `left: 50%; transform: translateX(-50%)`.
  - `.tab-badge` → absolute 7px amber dot with `box-shadow: 0 0 5px var(--amber)`, top-right of the item.
  - `.rail-nav` `padding-top: var(--u)`; `.top-bar` desktop gutter `0 var(--u3)` (≥760px container query).
  - Stays within D62/AC-27: the literal `8px` radius and 7px/glow dot are micro visual sizes;
    every colour remains a token.
- **Consequences**: Purely visual; all 29 B58 ACs and 9 stories still green (329 tests), `pnpm
  check` 0 errors. The rounded-count-pill treatment (radius 8px, not `--radius`) is now shared
  language between the AppShell rail badge and the Inbox count badge. B58 spec carries a
  matching amendment note.
- **Amends**: B58 implementation detail only (no AC, no API, no decision superseded)

## D74: AppShell desktop layout fix — container query can't target its own container
- **Date**: 2026-06-14
- **By**: top-level session (user-reported — "the app shell is the whole page layout but it's not there")
- **Context**: Reviewing the rendered Storybook story revealed the desktop layout was broken:
  the rail stacked **above** the content instead of beside it. `AppShell.svelte` put
  `container-type: inline-size` on `.app-shell` *and* used `@container (min-width:760px)` to
  switch `.app-shell`'s own `flex-direction: column → row`. An element cannot match an
  `@container` query against its **own** `container-type` — the query resolves against the
  nearest *ancestor* container — so that rule silently never applied and the root stayed
  `column`. The rail's descendant rules (`display:flex`, `width:212px`) *did* apply, so the
  rail looked styled while the overall layout collapsed to a vertical stack. The B58 tests
  asserted the rail (a descendant) but never the **root's** computed `flex-direction`, so the
  bug shipped green in B58 (bf7d54e) and survived the later cosmetic D73 pass.
- **Decision**: Keep `container-type` on the root `.app-shell` (AC-1 requires it) and move the
  responsive column→row switch to a new inner `.app-shell-layout` wrapper that holds the rail +
  frame. Because that wrapper is a *descendant* of the container, its `@container` query
  resolves correctly. This is the same container-on-parent / switch-on-child shape that
  `Container.svelte` + `Grid.collapse` already use. Added a regression assertion to the
  **Desktop Layout** story (rail right edge ≤ frame left edge + shared top = side-by-side, not
  stacked) and a stable `data-part="frame"` selector on the content column.
- **Consequences**: Desktop renders correctly (rail beside content, full height); mobile
  unchanged. All 29 ACs + 9 stories green (329 tests), `pnpm check` 0 errors. **General rule for
  this codebase**: the element carrying `container-type` and the element whose styles respond to
  that `@container` query must be **different** elements (parent vs descendant). B58 spec
  carries a matching amendment note.
- **Amends**: B58 (clarifies AC-1/AC-6/AC-7 structure; no API change, no decision superseded)

## D75: `pnpm test` is one-shot; lint-clean conventions for `pnpm check`
- **Date**: 2026-06-14
- **By**: top-level session (user-directed — "fix pnpm test and pnpm check")
- **Context**: Two release/quality-gate problems. (1) `"test": "vitest"` runs the **watch**
  watcher in a TTY — it hangs as a one-shot/CI/`prepublishOnly` gate (it only happened to exit
  in non-TTY runs). (2) `pnpm check` passed (0 errors) but emitted **8 warnings** across 6
  components, so it wasn't a clean gate: a CSS compat note (`Input` `-moz-appearance` with no
  standard `appearance`), three `state_referenced_locally` hints (`Select`/`Tabs`/`Accordion`
  reading a prop once to seed local state), and three a11y warnings (`Radio` `aria-invalid`,
  `Switch` label-click span, `Select` `<li>` option click).
- **Decision**:
  - **Scripts**: `"test": "vitest run"` (one-shot) + add `"test:watch": "vitest"`.
  - **`state_referenced_locally`** (intentional init-only read of a prop into `$state`): wrap the
    read in `untrack(() => prop)`. This is now the house pattern for seed-once-then-uncontrolled
    (or effect-synced) local state; it documents intent and keeps `check` clean.
  - **a11y false-positives**: suppress with a **justified** `svelte-ignore`, never by removing a
    load-bearing attribute. `Radio`'s `aria-invalid` is **required by AC-60** (Field wires it via
    context) — Svelte's role-table check is overly strict, so ignore
    `a11y_role_supports_aria_props_implicit`. `Select` options are an ARIA listbox whose keyboard
    nav lives on the container via `aria-activedescendant` (tested Arrow/Home/End/Enter), so the
    per-`<li>` `a11y_click_events_have_key_events` is ignored. `Switch`'s label is a pointer-only
    convenience mirroring the adjacent `role="switch"` button (AC-5/6/7), so its click/static
    warnings are ignored.
  - **CSS compat**: add the standard `appearance` alongside vendor-prefixed properties.
  - **`svelte-ignore` gotcha (this Svelte 5.55 toolchain)**: multiple codes on one comment
    (`<!-- svelte-ignore a b -->`) only honoured the **first** code. Use **one code per
    comment**, stacked; the `svelte-ignore` comment(s) must be the lines immediately preceding
    the element (a plain justification comment may sit above the ignore line, not between it and
    the element).
- **Consequences**: `pnpm check` → **0 errors, 0 warnings**; `pnpm test` → one-shot, **326
  passed**. No behaviour/API change — all suppressed warnings are documented false-positives or
  intentional reads. These gates are now usable for the proposed `prepublishOnly` (see the
  release-scripts discussion; not yet wired).
- **Amends**: none (tooling + cross-cutting code-quality convention; supersedes nothing)

## D76: B64 Enhanced Grid — `stackBelow` is container-query-native + tokenized, not viewport JS
- **Date**: 2026-06-15
- **By**: spec-writer (B64)
- **Context**: B64 adds three props to `Grid` — `template` (raw `grid-template-columns`
  escape hatch), `stackBelow` (collapse any grid to one column at a breakpoint), and
  `align` (`align-items`). The contested design choice is how `stackBelow` detects "below
  the breakpoint": a viewport `useMediaQuery`/`matchMedia` (JS), or a CSS `@container`
  rule keyed on a `data-stack` attribute (the B42 mechanism).
- **Decision**: `stackBelow` is a pure CSS `@container (max-width: <token-px>)` rule keyed
  on `data-stack`, with **zero new JS** — no `$effect`, no `matchMedia`, no `useMediaQuery`,
  no viewport `@media`. Tokenized union `'sm' | 'md' | 'lg'` maps to container max-widths
  **sm=480px / md=720px / lg=900px** (md and lg reuse B42's existing 720/900 breakpoints;
  sm=480px finalised by the user at the review checkpoint).
  Rationale: (1) viewport-coupling regresses B42's container-tracking model and would make
  `stackBelow` collapse inconsistently with the `cols` collapse; (2) JS collapse cannot run
  during SSR, producing a first-paint→hydrate layout flash that violates SSR-safe-by-default;
  (3) raw px props fragment the breakpoint scale (design-system anti-pattern). Also decided:
  `template` **owns** the columns (overrides `cols`) and **omits `data-cols`** so the B42
  cols-collapse rules cannot match it — a `template` grid collapses only via `stackBelow`.
  When both could apply, single-column (stack) wins below its threshold. `align` follows the
  `Inline.svelte` `data-align` + scoped-attribute-selector pattern, default `stretch`. Plus
  a latent gap-scale fix: `gapMap.md` `var(--u2)` → `var(--u3)` (16px → 24px), aligning Grid
  with the B25/`Inline` scale (D32).
- **Consequences**: Backward-compatible superset — every B42 AC and all 13 existing Grid
  stories stay green. One intentional behaviour change: existing `gap="md"` grids render at
  24px instead of 16px (no current test asserts the old value). Full testable contract in
  `wiki/specs/B64-enhanced-grid-api.md`. Spec approved as-specced at the 2026-06-15 review
  checkpoint; `sm` finalised at 480px (the only change from the drafted scale).
- **Amends**: extends B42 (D5 mechanism reuse); no decision superseded

## D77: Ship the AI-readable `docs/` in the published package
- **Date**: 2026-06-15
- **By**: top-level (user-approved)
- **Context**: The library's stated purpose (`vision.md`, `docs/index.md`) includes being
  consumed by AI coding assistants generating Svelte code against the design system. The
  `docs/*.md` set is written to be AI-readable, but the package only published `dist/`
  (`files: ["dist", …]`, `svelte-package` emits `src/lib → dist`), so the docs never reached
  consumers' `node_modules`.
- **Decision**: Publish `docs/` with the package. Added `"docs"` to `package.json` `files`
  (the docs ship from the repo root, not from `dist/`) and an `"./docs/*": "./docs/*"`
  `exports` subpath so consumers can also resolve them by module path (e.g. a Vite `?raw`
  import) — plain filesystem reads from `node_modules/@dxlbnl/ui/docs/` work regardless.
- **Consequences**: A downstream agent/tool reads the **version-matched** API docs locally
  instead of guessing or hitting a possibly-stale external site; docs and code stay in
  lockstep per release. Tarball grew ~100kB (markdown only). `pnpm run prepack` →
  `publint` **All good!** (no warning on the `.md` export). No code/test impact.
- **Amends**: none superseded

## D78: B66 — Accordion sticky headers stack via `display: contents` on `.acc-item` (sticky mode only)
- **Date**: 2026-06-16
- **By**: spec-writer (B66)
- **Context**: B59 (D68) shipped correct sticky offset arithmetic (`top` = Σ heights above,
  `bottom` = Σ heights below, `z-index = 10 + (n - i)`) but the headers do not stack: scrolling
  a tall open list down pins the first header, then un-sticks it the instant the second header
  arrives. **Root cause**: B59 wraps each `AccordionItem` in its own native
  `<details class="acc-item">`, so each sticky `<summary>`'s **containing block** is its own
  `<details>` — `position: sticky` is constrained to the containing block, so a header can only
  stay pinned while its own `<details>` is on screen and un-sticks when that `<details>` scrolls
  fully past. The design reference (`_design-refs/B59/Accordion.jsx`) renders a **flat**
  structure (header `<div>` and body `<div>` are direct siblings of the single accordion
  container), so all sticky headers share **one** containing block and tile into a top + bottom
  stack. The bug is **structural, not arithmetic** — the B59 offset math is untouched.
- **Decision**: In sticky mode only, give the per-item `<details class="acc-item">`
  **`display: contents`** via a scoped, sticky-keyed rule (e.g.
  `.acc-item:has(> [data-sticky="true"])`, or an item-level `data-sticky` mirror on the
  `<details>` keyed as `.acc-item[data-sticky="true"]`), using native CSS nesting (D45). With
  `display: contents` the `<details>` generates no box of its own and its children
  (`<summary class="acc-trigger">` + `<div class="acc-body">`) become layout children of
  `.accordion` — reproducing the reference's flat-sibling structure so every sticky `<summary>`
  shares `.accordion` as its single containing block and the existing offsets tile the headers
  into a top + bottom stack. The selector must **not** fire in non-sticky mode, so default-mode
  rendering stays byte-for-byte identical (zero regression). This preserves **D16** (native
  `<details>`, browser-owned open/close, no ARIA change) with a one-rule surface. Section
  separators in sticky mode are already provided by the `<summary>`'s top/bottom
  `--rule-strong` borders (B59 AC-12); the `.acc-item` `border-bottom` (which does not paint
  under `display: contents`) stays scoped to non-sticky mode. The B17/B59 height-animation
  `@supports (interpolate-size)` block is unaffected by the `<details>` display value and
  continues to hide closed bodies (and provides an explicit body-hide independent of UA
  `<details>` slot rendering).
- **Consequences**: No public API change (no new prop on `Accordion`/`AccordionItem`).
  The fix is pure scoped CSS — no render-path browser access added, SSR-safety (D52) unchanged.
  A new regression story scrolls a fixed-height `overflow:auto` wrapper and asserts (via
  `getBoundingClientRect()`) that the first header stays pinned in view at the bottom scroll
  position and headers tile rather than overlap. **Risk**: browser rendering of a `<details>`
  with `display: contents` (closed-body hide + open/close) is verified directly by AC-7/AC-8 in
  the Playwright test browser (OQ-1). If it proves unsound, the specified fallback is a flat
  sibling restructure that drops native `<details>` and drives open/close from `$state` —
  heavier, hence the second choice only. `:has()` is supported in the evergreen/Playwright
  target (OQ-2).
- **Supersedes**: none (refines D68's structure; D68's offset/registry model is unchanged)

## D79: B65 — AccordionItem `actions` click-guard uses `onclick` preventDefault, not stopPropagation
- **Date**: 2026-06-16
- **By**: spec-writer (B65)
- **Context**: B65 adds an optional `actions?: Snippet` to `AccordionItem`, rendered inside
  the `<summary>` next to the chevron (`title … [actions] ›`). Clicking inside the actions
  area must NOT toggle the `<details>`. The design reference
  (`_design-refs/B59/Accordion.jsx`) guards its `s.controls` wrapper with
  `onClick={(e) => e.stopPropagation()}` — which works there because the reference toggles
  via a `<button>` click handler on an ancestor. Our component uses a native `<summary>`,
  where toggling is the summary's **own default action**, not an ancestor click side effect.
  `stopPropagation` stops the click from bubbling but does NOT cancel the summary's default
  toggle, so it is the wrong tool here.
- **Decision**: The actions wrapper (`<span class="acc-actions">`) carries
  `onclick={(e) => e.preventDefault()}`. `preventDefault()` cancels the `<summary>`'s default
  toggle for any click originating inside the actions subtree, so an interactive control in
  `actions` does not open/close the accordion while its own handler still fires. The same
  single `onclick` guard also covers **keyboard** activation: pressing Enter/Space on a focused
  button dispatches a bubbling synthetic `click`, which the wrapper's `onclick` intercepts — no
  separate `keydown` guard is specified. The guard is scoped to the actions wrapper only, so a
  click on the title/summary area outside it still toggles normally. `actions` renders inside
  both `<summary>` branches (sticky + non-sticky); because it is extra content in the same
  measured `<summary>`, the D68/D78 sticky offset math is untouched.
- **Consequences**: No change to `Accordion.svelte`, the sticky registry, or the offset
  arithmetic. The B65 test asserts both a mouse click and a keyboard activation leave
  `details.open` unchanged while the control's handler fires, AND that a title-area click still
  toggles (proving the guard is scoped). Risk: if the single `onclick` guard proves insufficient
  for keyboard activation in the Playwright test browser, the implementer may add a `keydown`
  guard — the observable contract (no toggle on activation, control still activates) is
  unchanged either way.
- **Supersedes**: none

## D80: B67 — Conditional override of the native `<details>` toggle for smart scroll-to-content (sticky mode only)
- **Date**: 2026-06-16
- **By**: spec-writer (B67)
- **Context**: In a sticky `Accordion` (B59/D68 offsets + B66/D78 stacking), opening a tall
  section often leaves its body below the fold or hidden behind the pinned header stack. B67
  makes a header click smart-scroll the section's content into a readable position (header
  pinned in its top-stack slot, body revealed below). The agreed interaction model
  (manager + user, 2026-06-16) is: **closed** → open + scroll; **open but content not fully
  visible** → scroll and do **not** close; **open and content already fully visible** →
  native close. The middle case conditionally cancels the native `<details>` close-on-click
  toggle, so it touches **D16** ("native `<details>`, browser-owned open/close, no JS
  toggle"). Because B67 overrides native disclosure, the keyboard (Enter/Space) and
  screen-reader (expanded/collapsed) semantics had to be made rigorous.
- **Decision**: In sticky mode only, add a single `onclick` to the sticky `<summary>` (the
  non-sticky `<summary>` branch is untouched — zero regression). All activation paths —
  mouse click, keyboard Enter, keyboard Space on a focused `<summary>` — dispatch **one**
  bubbling `click` on the `<summary>` (same fact D79 relies on), so the single `onclick`
  intercepts every path; **no separate `keydown` handler**. The native toggle is the
  click's **default action**, running after handlers, so inside the handler `details.open`
  reflects the pre-activation state (`false` ⇒ about to open, `true` ⇒ about to close) and
  is cancellable via `e.preventDefault()`. Handler logic: (1) if `e.defaultPrevented`
  already true (the D79 `.acc-actions` guard ran first) → do nothing (no scroll, no toggle);
  (2) closed (`open===false`) → let native open proceed, then scroll into the pinned slot;
  (3) open + content **not** fully visible → `preventDefault()` (stay open) + scroll;
  (4) open + content fully visible → do nothing (native close). "Fully visible" = the
  `.acc-body` top is at/below the pinned header stack (`>= container.top + topOffset(i)`)
  **and** its bottom is at/above the container's visible bottom. The pinned-slot scroll
  target lands the `<summary>` top at `container.top + topOffset(i)`, reusing the registry's
  `topOffset(i)` (D68). The nearest scrollable ancestor is found at activation time (nearest
  ancestor with `overflow-y` auto/scroll/overlay), browser-only, no `$app/environment`
  (D52); if none exists the behaviour degrades to native toggle only and nothing throws.
  `prefers-reduced-motion: reduce` ⇒ instant scroll, else smooth (read at activation time).
- **Accessibility justification**: the override only ever **suppresses a close** — it never
  opens/closes out of step with the `<details>` `open` attribute. When a close is prevented
  (case 3) the section genuinely stays open, so the browser-owned `aria-expanded`/disclosure
  announcement stays truthful with **no** added/removed/manual `aria-*`. Keyboard parity is
  intrinsic because Enter/Space and mouse all funnel through the same `click`. The B65/D79
  actions guard still holds: a click inside `.acc-actions` neither toggles nor scrolls.
  WCAG 2.1 AA is verified by the a11y addon (zero violations) on the new/updated sticky
  stories.
- **Consequences**: No public API change (no new prop on `Accordion`/`AccordionItem`); both
  remain exported. The change is confined to the sticky `<summary>` branch of
  `AccordionItem.svelte` (an `onclick` + helper logic in event handlers / a browser-only
  `$effect`); the registry, offset arithmetic, `display: contents` stacking, and sticky
  surface/border CSS are untouched. SSR-safety (D52) preserved — all DOM/scroll/`matchMedia`
  access is in handlers / browser-only `$effect`. Tests are Storybook play functions that
  drive `wrapper.scrollTop` and assert `details.open` + `.acc-body`
  `getBoundingClientRect()` after settle, with `±2px` tolerance (relationships, not exact
  pixels, per D69). This is a **conditional, narrow** override of D16 (suppress-close only),
  not a wholesale move to JS-owned open state.
- **Supersedes**: none (narrows D16 for the sticky scroll-to-content case; D16's
  native-`<details>` model otherwise stands, and the offset/stacking model of D68/D78 is
  unchanged)

## D81: B68 — AccordionItem header aligned to the design: leading `▸`/`▾` glyph + leading-icon layout
- **Date**: 2026-06-16
- **By**: spec-writer (B68)
- **Context**: B59 deliberately kept the trailing rotating `›` chevron and listed a glyph
  change as out of scope ("the reference uses `▸`/`▾`; the existing component uses the
  rotating `›`. No glyph change is made."). The user now wants the `AccordionItem` header to
  match the live DesignSync source (`ui_kits/components/Accordion.jsx`, read 2026-06-16;
  identical to `wiki/specs/_design-refs/B59/Accordion.jsx`), whose header is a leading
  disclosure glyph that **swaps character** (`▸` closed → `▾` open, no rotation), a `13px` /
  `0.06em` uppercase mono title that flexes to fill the row, and controls flush at the right
  edge. The trailing-chevron layout is also why the B65 `actions` looked cramped (they sat
  between the title and the rotating chevron rather than at the row's right edge).
- **Decision**: Realign the `<summary>` header in **both** branches (sticky + non-sticky) of
  `AccordionItem.svelte`. New child order: `.acc-icon` (first) → `.acc-title` → `.acc-actions`
  (last, when present). The glyph becomes an **empty** `aria-hidden` `<span class="acc-icon">`
  whose character comes from a CSS pseudo-element driven off the native `[open]` attribute —
  `.acc-icon::before { content: "▸" }` and `details[open] .acc-icon::before { content: "▾" }`
  (no JS, no Svelte `open` var, because the native toggle flips the attribute not the var). The
  `transform: rotate(90deg)` rotation is removed; the amber-open / ink-faint-closed colour is
  kept (`12px`, `width:12px`, mono). The title becomes `13px` / `letter-spacing:0.06em` /
  uppercase / `var(--ink)` / `flex:1 1 auto; min-width:0` with single-line ellipsis. The row
  gets a consistent `gap:12px`, `padding:12px 16px` kept. Tokens only (D62) — no new colours/
  tokens (`--mono`, `--ink`, `--ink-faint`, `--amber`). No public API change; both components
  stay exported. The B65/D79 `.acc-actions` click-guard, the D68/D78 sticky offset + `display:
  contents` model, and the D80 smart-scroll are untouched. This is the **visual-only track**
  (D42): `spec-writer → implementer → reviewer`, no test-writer; the reviewer verifies by diff
  + opening the stories.
- **Consequences**: Three existing play-function assertions in `Accordion.stories.svelte` that
  encoded the OLD glyph are updated to the new layout (deliberate updates, not weakenings): the
  "Default" story's literal-`›` `textContent` check, the "Toggle Interaction" story's
  `transform !== "none"` rotation check, and the B65 "With Actions" story's `title → actions →
  icon` order check (now `icon → title → actions`). All other stories and the a11y audit pass
  unchanged. Out of scope (separate API features, possible follow-ups): `count` badge,
  `multiple`, controlled mode, `flush`.
- **Supersedes**: the B59 spec "Out of scope — Glyph change" note (kept the rotating `›`); the
  glyph + header layout now follow the design. D16's native-`<details>` model and the D68/D78
  sticky model otherwise stand.
- **Implementation note (implementer, B68)**: The glyph carries **no** `transition` at all.
  The spec permitted an optional `transition: color var(--transition)` on `.acc-icon`
  ("keep a color transition if it reads cleanly"). It did not read cleanly: the existing
  "Toggle Interaction" AC-12 assertion reads `getComputedStyle(icon).color` immediately after
  the open click and expects exactly `var(--amber)` (`rgb(255,179,71)`); a colour transition
  made that read catch a mid-animation value (`rgb(199,159,95)`) and fail. Since the spec
  marks the transition optional ("either is acceptable"), it was dropped so the open-state
  colour resolves instantly and the surviving AC-12 colour assertion stays meaningful and
  green. No other behaviour changes.

## D82: B67 — Keyboard activation of a `<summary>` is not driveable in the Vitest/Playwright harness; AC-6 rides the click path
- **Date**: 2026-06-16
- **By**: test-writer (B67)
- **Context**: B67's AC-6 requires keyboard parity — Enter and Space on a focused
  `<summary>` must reproduce the same three smart-scroll outcomes as a mouse click. The
  spec's mechanism (D79/D80) is that a single `<summary>` `onclick` intercepts **all**
  activation paths because Enter/Space on a `<summary>` synthesise a bubbling `click`. I
  probed this in the actual harness (a throwaway `Probe.stories.svelte`): for a focused
  native `<summary>`, `userEvent.keyboard('{Enter}')` → no toggle, `userEvent.keyboard(' ')`
  → no toggle, `userEvent.click(...)` → toggles. Result: **`enter=false space=false
  click=true`**. So in this Vitest browser-mode / Playwright runner, keyboard activation
  does **not** synthesise the `<summary>`'s native disclosure click (unlike a real browser,
  and unlike a real `<button>`, which *does* get keyboard activation here — the B65 "With
  Actions" story drives its actions `<button>` via Enter/Space and passes).
- **Decision**: Do **not** drive `<summary>` Enter/Space in the B67 stories — those drives
  produce no event in the harness and would assert nothing meaningful (they'd false-fail
  regardless of the feature). AC-6's three cases are covered by the **mouse-click** path in
  the "Smart Scroll On Header Click" story; because the production handler is a single
  `onclick` that every activation path funnels through (D79/D80), the click outcome IS the
  keyboard outcome. The harness gap is documented inline in the story. AC-8's keyboard
  portion (Enter/Space on the actions `<button>`) **is** driven, because real `<button>`
  keyboard activation works in the harness. The graceful-degradation story (AC-9) likewise
  uses clicks only for the same reason.
- **Consequences**: The reviewer/implementer should not read a "missing summary-keyboard
  toggle" as a feature bug — it is a runner limitation. If true keyboard parity ever needs
  asserting end-to-end, it must be done outside this harness (e.g. a real-browser Playwright
  spec or `dispatchEvent` of a synthetic `click`), which is out of scope for B67's story
  set. The two B67 stories appended to `Accordion.sticky.stories.svelte` are "Smart Scroll
  On Header Click" (AC-3/4/5/6-via-click/8/10) and "Smart Scroll Degrades Without A Scroll
  Ancestor" (AC-9).

## D83: B67 — Smart-scroll uses a single module-level rAF convergence loop, not a one-shot scroll
- **Date**: 2026-06-16
- **By**: implementer (B67)
- **Context**: D80 specified the smart-scroll math (`container.scrollTop += summary.rect.top
  − container.rect.top − topOffset(i)`) and left the post-open scheduling primitive open
  (OQ-2). A single one-shot scroll landed the closed→open (AC-3) and open-off-screen (AC-4)
  cases ~12.5px short of the pinned slot, so the test's `waitFor` never settled. Two causes:
  (1) the `<summary>` is `position: sticky`, so once it pins at its slot its
  `getBoundingClientRect().top` no longer moves linearly with `scrollTop` — a single delta
  under-corrects; (2) the open-body `interpolate-size` height animation shifts layout over
  several frames after the click, moving the target. A naive per-item rAF loop then exposed a
  second bug: a stale loop from a *previously* activated header whose slot is physically
  unreachable (e.g. the last/bottom-pinned section, delta permanently ≈ −138px) kept mutating
  the shared container `scrollTop` every frame, fighting the current header's loop so neither
  converged.
- **Decision**: `scrollIntoPinnedSlot` (in `AccordionItem.svelte`) runs a re-measuring rAF
  loop that re-applies the delta each frame until the summary lands (`|delta| ≤ 0.5px`), the
  container clamps (a delta was requested but `scrollTop` did not change → target outside the
  scrollable range), or a 60-frame budget elapses. Only **one** such loop runs at a time across
  *all* `AccordionItem`s, tracked by a module-level `activeScrollRaf` in a `<script module>`
  block; every new activation calls `cancelActiveScroll()` first, so a stale unreachable-target
  loop can never fight the current scroll. `prefers-reduced-motion: reduce` takes the instant
  branch (single `scrollTop +=` delta, no loop), read at activation time (D52). The closed→open
  case schedules the first `scrollIntoPinnedSlot` via one `requestAnimationFrame` so the native
  open has applied before measuring.
- **Consequences**: AC-2/AC-3/AC-4 land the summary within the ±2px tolerance reliably in the
  Playwright/Vitest harness despite sticky pinning + the body-open animation. The loop is
  self-terminating (no leaked rAF). The module-level single-flight token means concurrent
  programmatic scrolls of *different* containers would serialise, which is acceptable (only one
  user activation happens at a time). No public API, registry, offset math, `display: contents`
  rule, sticky CSS, or the non-sticky branch changed; the D79 `.acc-actions` guard is intact.
- **Supersedes**: none (implements D80/OQ-2's left-open scheduling choice)
- **Superseded by**: D84

## D84: B67 follow-up — body-anchored scroll target + native `scrollTo`, and a "would-the-click-move-the-scroll" close test
- **Date**: 2026-06-16
- **By**: top-level session (direct fix at the user's request — "just write tests and fix it yourself", no backlog item)
- **Context**: Live review found two bugs the B67 stories missed. (1) Clicking a header pinned
  in the **top stack** (scrolled past) did not scroll to it: D80/D83 computed the target from the
  pinned `<summary>`'s rect, which sits at its slot regardless of scroll → delta ≈ 0 → no move.
  (2) An open section with a body **taller than the viewport** could never be closed: the close
  path required the whole body to be "fully visible", which a tall body never is, so every click
  scrolled instead of collapsing. Separately, D83's module-level re-measuring rAF loop fought the
  browser's **scroll anchoring** (a ~2px nudge during the open-body animation) and could linger
  across rapid scroll changes.
- **Decision**: (a) Compute the scroll target from the **non-sticky `.acc-body`** flow position
  (`sectionDelta = (body.top − summary.offsetHeight) − container.top − offset`), which tracks the
  real scroll position even when the `<summary>` is pinned. (b) Replace the rAF convergence loop
  (and the module-level `activeScrollRaf` single-flight token) with a **single native
  `container.scrollTo({ top, behavior })`** — native scrolling is superseded by any later scroll,
  so it never fights an external scroll and needs no re-measuring. (c) For **closed→open**, scroll
  on the body's `transitionend` (height) with a 350ms timeout fallback, so the open-body animation
  has settled (no scroll-anchoring drift) before the one scroll. (d) Decide **scroll vs native
  close** by whether the click would actually move the scroll: `|clamp(scrollTop+delta) −
  scrollTop| > 2px` → preventDefault + scroll (stay open); otherwise let the native toggle close
  it — so a section is always closable once it is at its readable slot, regardless of body height.
- **Consequences**: clicking a scrolled-past header scrolls to it; tall sections can be closed;
  `prefers-reduced-motion` → `behavior:'auto'`. New regression story "Scroll Up To A Pinned
  Header, Then Close" covers both bugs. 344/344 green (stable ×2), `pnpm check` clean. No public
  API / registry / offset / `display:contents` / non-sticky / D79-guard change. D80's three-case
  interaction model is unchanged; only the target math, the scheduling primitive, and the close
  test are revised.
- **Supersedes**: D83 (the rAF convergence loop + module-level single-flight token are removed);
  refines D80 (the close decision is now "would the click move the scroll", not "is the body
  fully visible").


## D85: Select panel rendered in the top layer via native Popover API

- **Date**: 2026-06-17
- **By**: Claude (inline implementation, user-directed)
- **Context**: `.select-panel` was `position: absolute` inside `.select` (which has `position: relative`). This caused the panel to be clipped by `overflow: hidden` / `overflow: scroll` ancestor elements — notably inside `<dialog>` and scrollable modal containers. The panel also couldn't layer above a `<dialog>` because `z-index: 50` is below the top layer.
- **Decision**: The `<ul class="select-panel">` is now rendered with `popover="manual"`. On open, `showPopover()` is called in a `$effect` after the element mounts, promoting it to the browser's top layer. The element stays in its original DOM position (inside `.select`) — `showPopover()` does not move the element in the tree; it only changes the painting layer. Positioning uses CSS anchor positioning (`anchor-name` on the trigger, `position-anchor` + `anchor(bottom)` / `anchor(left)` / `anchor-size(width)` on the panel) with a JS `getBoundingClientRect` fallback that sets `position: fixed` inline styles for browsers lacking CSS anchor positioning support. `{#if open}` conditional rendering is preserved so `queryByRole("listbox")` returns null when closed, keeping all Storybook stories green. The outside-click handler is unchanged — `rootEl.contains(target)` still works because the DOM tree position is unchanged.
- **Consequences**: Panel always escapes overflow/scroll ancestors. Panel layers correctly above `<dialog>` (both in the top layer). No consumer API change — `options`, `value`, `onchange`, etc. are untouched. `position: relative` on `.select` is now unused for panel positioning but harmless. CSS anchor positioning requires Chrome 125+ for the CSS path; the JS fallback covers older browsers and repositions only on open (no scroll-tracking). One unique `--sel-<random>` anchor name is generated per component instance to avoid cross-instance collisions.
- **Supersedes**: none (extends D10 — fully custom listbox).

## D86: Every version also goes to GitHub Packages

- **Date**: 2027-01-01
- **By**: Claude (user-directed)
- **Context**: The SiteWeave packages are private and live on GitHub Packages under `@dxlbnl`. An `.npmrc` points a scope to one registry, so a site that installs them there cannot get `@dxlbnl/ui` from npm.
- **Decision**: `.github/workflows/github-packages.yml` publishes the version in `package.json` to GitHub Packages after a push to `main`, unless it is there already. The package stays public. Publishing to npm stays manual and remains the default registry.
- **Consequences**: A new version needs no extra step for GitHub Packages. `package.json` has a `repository` field, which links the package to this repo.
- **Supersedes**: none
