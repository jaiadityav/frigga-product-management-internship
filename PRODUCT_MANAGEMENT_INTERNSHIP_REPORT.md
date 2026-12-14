# Product Management Internship Report

**Date:** Current session  
**Repository:** `todomvc-master` (TodoMVC v2.0.0)  
**Tool:** CodeZero (Code0)

---

## 1. Project overview

TodoMVC is a reference project created by Addy Osmani (2011) and maintained by the TasteJS team. It implements the **same Todo application** in many JavaScript frameworks (React, Vue, Svelte, Angular, Preact, Lit, and many legacy frameworks) so developers can compare syntax, structure, and idioms side by side. Every example follows a shared **Application Specification** (`app-spec.md`).

Key facts (verified from repository files):

- **Root:** `C:\Users\ASUS\Downloads\todomvc-master\todomvc-master`
- **Version:** 2.0.0 (`package.json`)
- **Actively maintained examples (7):** React 19, Vue 3.5, Angular 21, Svelte 5, Preact 10, Lit 3.3, React Redux 9
- **Legacy examples:** 30+ frameworks in `examples/` (Backbone, Knockout, Ember, jQuery, vanilla JS, etc.)
- **Shared assets:** `todomvc-app-css`, `todomvc-common` (base CSS), Cypress test suite, Express dev server
- **Spec:** `app-spec.md` defines required behaviour: add, edit, toggle, filter, route, persist, clear completed
- **Benchmark:** The implementations are used by the Speedometer cross-browser benchmark.

Product objectives (from the PRD work):

- O1: Fair comparison — all maintained examples functionally identical
- O2: Teach by example
- O3: Inclusive by default (a11y, responsive, keyboard)
- O4: No regressions
- O5: Maintainable across frameworks

---

## 2. Repository exploration

### How the repository was found

No repositories were indexed in the organisation (`code0__list_repositories` returned none). I located the checkout on disk using a shell command:

```bash
cd C:\Users\ASUS && dir /b /s /ad todo* 2>nul
```

Result: `C:\Users\ASUS\Downloads\todomvc-master\todomvc-master`.

### Exploration steps (actual)

| Step | Action | Outcome |
|------|--------|---------|
| List root | `list_dir` | Saw `readme.md`, `app-spec.md`, `index.html`, `examples/`, `cypress/`, `tests/`, `site-assets/`, `media/`, `server.js`, `package.json` |
| Read `readme.md`, `index.html`, `app-spec.md`, `package.json` | `read_file` | Product overview, framework list, behavioural contract, test scripts |
| List `examples/` | `list_dir` | 37 framework folders |
| Inspect React example | `list_dir`, `read_file` (multiple) | `src/index.js`, `src/todo/app.jsx`, `reducer.js`, `constants.js`, `components/*.jsx` |
| Inspect vanilla JS (es6) example | `read_file` | `app.js`, `model.js`, `view.js`, `controller.js`, `store.js` |
| Read test suite | `read_file` (`tests/README.md`, `cypress/e2e/spec.cy.js`) | Cypress spec parameterised by framework; `noLocalStorageCheck` includes `react: true` |
| Search for `localStorage` in React example | `search` | No matches — confirmed in-memory only |

All reads used local file tools and saw uncommitted working tree. No test/build was run.

---

## 3. At least 10 product improvement opportunities

| # | Opportunity | Category | Status |
|---|-------------|----------|--------|
| 1 | Accessibility enhancements (ARIA roles, live regions, focus management, keyboard operability) | A11y | Observed |
| 2 | Mobile-friendly responsive design (≥48px tap targets, no horizontal scroll) | UX / Mobile | Observed |
| 3 | Keyboard shortcuts (Enter add, Escape cancel, ArrowUp/Down navigate, Space toggle, Delete remove) | UX / Power user | Observed |
| 4 | Undo / Redo | Feature | Potential |
| 5 | Automated UI testing for all examples (expand Cypress to a11y, responsive, keyboard) | Quality | Observed |
| 6 | Offline-first capability with sync (service workers) | Feature | Potential |
| 7 | Multi-language support (i18n) | Feature | Potential |
| 8 | Customisable themes via CSS variables | UX | Potential |
| 9 | Dark mode UI theme | UX | Potential |
| 10 | Visual feedback / loading indicators | UX | Potential |

---

## 4. Prioritisation of all improvements

Criteria: User Impact (1–5), Implementation Effort (1–5, lower better), Urgency (1–5), Product Value (1–5, higher better). Priority label: High / Medium / Low.

| Rank | Opportunity | Priority | Rationale |
|------|-------------|----------|-----------|
| 1 | Accessibility enhancements | High | Critical for inclusive users; moderate effort; not urgent but essential for a public teaching example; high product value |
| 2 | Mobile-friendly responsive design | High | Large audience; moderate effort; moderate urgency; high product value |
| 3 | Keyboard shortcuts | High | High impact for power users; low effort; moderate urgency; high product value |
| 4 | Undo / Redo | High | High impact for editing safety; moderate effort; low urgency; high product value |
| 5 | Automated UI testing for all examples | High | High impact on quality; moderate–high effort; low urgency for users; high product value |
| 6 | Offline-first capability with sync | Medium-Low | High impact; high effort; low urgency; medium product value |
| 7 | Multi-language support | Medium | Moderate impact; high effort; low urgency; medium product value |
| 8 | Customisable themes via CSS variables | Medium | Moderate impact; moderate effort; low urgency; medium product value |
| 9 | Dark mode | Medium | Moderate impact; moderate effort; low urgency; medium product value |
| 10 | Visual feedback / loading indicators | Medium | Moderate impact; very low effort; moderate urgency; medium product value |

---

## 5. Three feature proposals

Each proposal includes: feature name, problem, target users, proposed solution, key functionality, user benefits, product impact, challenges, success metrics, acceptance criteria.

### Feature 1 — Accessible TodoMVC [Proposed]
- **Problem:** Screen-reader and keyboard-only users cannot operate examples (no live regions, focus management, Escape handling).
- **Solution:** Systematic a11y pass: correct names/roles/states, visible focus, logical focus order, focus movement rules, live announcements.
- **Key functionality:** FR-A1 (ARIA roles/labels), FR-A2 (focus order + visible focus), FR-A3 (focus moves after add/edit/delete), FR-A4 (counter/filter live announcements), FR-A5 (programmatic state for completed/editing/filter).
- **Success metrics:** 0 critical axe violations; Lighthouse a11y ≥95; 100% core actions keyboard-operable; ≥2 a11y tester feedback.
- **Acceptance criteria (AC-F1):** 6 criteria — see PRD.

### Feature 2 — Responsive TodoMVC [Proposed]
- **Problem:** Desktop-only layout is cramped on phones/tablets.
- **Solution:** Fluid layout in shared CSS with breakpoints (mobile <600px, tablet 600–900px, desktop >900px); stacked footer; ≥48px tap targets.
- **Key functionality:** FR-R1 (no horizontal scroll at 320/768/1440px), FR-R2 (breakpoints), FR-R3 (≥48px targets on touch), FR-R4 (all functions reachable at every breakpoint).
- **Success metrics:** No horizontal scroll; Lighthouse mobile +15%; 90% elements adapt.
- **Acceptance criteria (AC-F2):** 5 criteria.

### Feature 3 — Keyboard-Centric TodoMVC [Proposed]
- **Problem:** Partial keyboard support; no navigation, toggle, delete shortcuts.
- **Solution:** Single documented shortcut set: Enter (add/edit), Escape (cancel), ArrowUp/Down (navigate), Space (toggle), Delete (remove focused), `?` (help).
- **Key functionality:** FR-K1 (Arrow navigation), FR-K2 (Space toggle), FR-K3 (Enter edit; Escape cancel), FR-K4 (Delete remove), FR-K5 (`?` help), FR-K6 (documented identically).
- **Success metrics:** All core actions shortcut-operable; ≥20% faster add/edit; ≥70% users adopt ≥1 shortcut.
- **Acceptance criteria (AC-F3):** 6 criteria.

---

## 6. Complete PRD

### 6.1 Product overview and objectives
TodoMVC is a collection of functionally identical Todo applications implemented across many JavaScript frameworks, plus a shared spec, homepage, shared styling packages, and a Cypress test suite. Its purpose is to help developers compare frameworks on equal footing and to serve as a teaching example.

Objectives:
- O1: Fair comparison — examples functionally identical
- O2: Teach by example
- O3: Inclusive by default (a11y, responsive, keyboard)
- O4: No regressions
- O5: Maintainable across frameworks

### 6.2 Problem statement
Three verified problems block wider use:
1. **Accessibility is inconsistent** — React example lacks live regions, Escape-to-cancel-edit, focus management, and `aria-current` on filters.
2. **Layout is desktop-centric** — shared CSS is desktop-only; cramped on phones/tablets.
3. **Keyboard interaction is partial** — no Arrow navigation, no Delete-to-remove, no Space toggle, no `?` help.

### 6.3 Target users and user personas

| Persona | Description | Primary goal | Key needs |
|---------|-------------|--------------|-----------|
| Maya — Framework evaluator | Front-end developer choosing a framework | Build/run same Todo app in 2–3 frameworks and compare | Identical behaviour; readable code; fast local run |
| Alex — Learner | Student/self-taught developer | Follow one example end-to-end | Clear spec; predictable behaviour; helpful footer hints |
| Sam — Keyboard / assistive-tech user | Developer/learner using keyboard only or screen reader | Complete every task without a mouse | Logical focus order, visible focus, ARIA labels/states, live announcements |
| Priya — Mobile evaluator | Developer testing on phone/tablet | Judge app feel on real small screen | Fluid layout, readable text, ≥48px touch targets, no horizontal scroll |
| Jordan — Contributor/maintainer | Open-source contributor | Implement spec in new framework | Written spec; shared tests; shared CSS; clear acceptance checks |

### 6.4 User needs and pain points

| # | Need | Pain point observed today | Feature |
|---|------|---------------------------|---------|
| N1 | Operate every control by keyboard/screen reader | Focus not managed after add/edit/delete; counter not announced; Escape not handled | Accessibility (F1) |
| N2 | Use app comfortably on any screen size | Desktop-width layout; small controls; footer crowding | Responsive (F2) |
| N3 | Work fast without mouse | No way to move between items/toggle/delete from keyboard; shortcuts undocumented | Keyboard-Centric (F3) |
| N4 | Trust all frameworks behave the same | Spec + tests exist but a11y/responsive/keyboard not in spec/tests | All three: spec + tests updated |
| N5 | Learn good practice, not just syntax | Examples model mouse-first interaction | All three |

### 6.5 User stories

**Existing behaviour to preserve:**

| ID | Story | Priority |
|----|-------|----------|
| US-E1 | I can add a todo by typing and pressing Enter; input clears; empty input ignored | Must |
| US-E2 | I can mark one todo complete/incomplete, and toggle all | Must |
| US-E3 | I can edit by double-clicking; Enter/blur saves; Escape cancels; empty deletes | Must |
| US-E4 | I can delete via remove button; filter All/Active/Completed via `#/`; see counter; clear completed | Must |
| US-E5 | Main list and footer hidden when no todos | Must |

**New behaviour:**

| ID | Story | Priority |
|----|-------|----------|
| US-A1 | Every control has correct name/role/state for screen readers | Must (F1) |
| US-A2 | Focus moves predictably after add/edit/delete; visible focus indicator | Must (F1) |
| US-A3 | Counter and filter selection announced | Must (F1) |
| US-R1 | Layout reflows on phone/tablet with no horizontal scroll | Must (F2) |
| US-R2 | Counter, filters, clear-completed reachable at narrow widths | Must (F2) |
| US-K1 | ArrowUp/Down navigate items; Space toggles; Delete removes; Enter edits | Must (F3) |
| US-K2 | `?` shows shortcut help | Should (F3) |
| US-K3 | Browser/OS shortcuts not overridden | Must (F3) |

### 6.6 Functional requirements

**Existing (FR-E):**

| ID | Requirement |
|----|-------------|
| FR-E1 | New todo input auto-focused on load; Enter creates trimmed non-empty todo and clears input |
| FR-E2 | Item checkbox toggles `completed`; toggle-all sets all items to its state |
| FR-E3 | Double-click label enters editing; save on Enter/blur; Escape discards; empty saves deletes |
| FR-E4 | Hover reveals destroy button; clicking deletes item |
| FR-E5 | Counter shows active count in `<strong>` with correct pluralisation |
| FR-E6 | "Clear completed" removes completed items; hidden when none completed |
| FR-E7 | Hash routing `#/`, `#/active`, `#/completed` filters model; updates selected filter; respects back button |
| FR-E8 | `#main`/`#footer` hidden when no todos |

**Proposed (FR-A / FR-R / FR-K):**

| ID | Requirement | Feature |
|----|-------------|---------|
| FR-A1 | Interactive elements expose correct names/roles/states (native semantics first) | F1 |
| FR-A2 | Focus order logical; visible focus indicator always present | F1 |
| FR-A3 | Focus moves predictably after add/edit/delete/toggle | F1/F3 |
| FR-A4 | Counter and filter changes announced via polite live region | F1 |
| FR-A5 | Completed/editing/filter state programmatically determinable | F1 |
| FR-R1 | No horizontal scroll at 320px/768px/1440px | F2 |
| FR-R2 | Breakpoints at mobile/tablet/desktop adjust layout/footer/type | F2 |
| FR-R3 | Tap targets ≥48px on touch viewports; text readable without zoom | F2 |
| FR-R4 | All existing functions reachable/operable at every breakpoint | F2 |
| FR-K1 | ArrowUp/Down move focus between todo items | F3 |
| FR-K2 | Space toggles focused item completion | F3 |
| FR-K3 | Enter starts edit; Enter/blur saves; Escape cancels | F3 |
| FR-K4 | Delete key removes focused item | F3 |
| FR-K5 | `?` shows shortcut help dialog; dismissible | F3 |
| FR-K6 | Shortcuts documented identically in spec, READMEs, help dialog | F3 |

### 6.7 Non-functional requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-1 | Consistency | Every maintained example passes same Cypress spec plus new a11y/responsive/keyboard checks; no example diverges in user-visible behaviour |
| NFR-2 | Performance | No material regression in bundle size or runtime; TodoMVC feeds Speedometer so changes stay lightweight |
| NFR-3 | Compatibility | Works in evergreen browsers (latest Chrome, Firefox, Safari, Edge); Node ≥20.19.0 per root `package.json` |
| NFR-4 | Maintainability | Shared changes live in spec, `todomvc-app-css`/`todomvc-common`, or shared tests where possible |
| NFR-5 | Testability | New behaviour covered by automated checks (axe-core for a11y, viewport tests for responsive, Cypress keyboard events); Lit shadow-DOM limitations handled or explicitly excluded |
| NFR-6 | Privacy/security | No backend, accounts, or network calls; persistence remains local (`localStorage` where an example persists; modern examples in-memory only) |
| NFR-7 | Documentation | `app-spec.md`, homepage notes, per-example READMEs describe new behaviour; legacy examples labelled historical |

### 6.8 Detailed feature descriptions

**Feature 1 — Accessible TodoMVC.** Problem: screen-reader/keyboard users cannot operate examples. Solution: systematic a11y pass across maintained examples — correct names/roles/states, visible focus, logical focus management, live announcements — verified by axe checks and screen-reader testing. Benefits: inclusive operation; model of inclusive UI for teaching. Impact: higher adoption by education/a11y orgs. Challenges: many independent implementations to update; Lit shadow DOM complicates testing.

**Feature 2 — Responsive TodoMVC.** Problem: desktop-only layout cramped on phones/tablets. Solution: fluid layout in shared CSS with three breakpoints; stacked footer; ≥48px targets. Benefits: readable/tappable on any device; wider audience. Impact: widens audience to mobile-first developers. Challenges: shared CSS is external dependency consumed by examples — needs versioning and per-framework re-verification.

**Feature 3 — Keyboard-Centric TodoMVC.** Problem: keyboard support partial and undocumented. Solution: single documented shortcut set (Enter add/edit, Escape cancel, ArrowUp/Down navigate, Space toggle, Delete remove, `?` help). Benefits: faster task completion; full keyboard-only operation; discoverability. Impact: positions TodoMVC as developer-friendly reference. Challenges: shortcut conflicts with framework/browser defaults; ensuring identical behaviour across 7 frameworks.

### 6.9 User journeys and workflows

**Journey 1 — Maya evaluates two frameworks.** Opens todomvc.com, picks React, runs `npm install && npm run serve`. Adds, completes, edits, filters todos on desktop — behaviour matches Vue example exactly [Existing]. Resizes to phone width — footer stacks, tap targets grow, nothing scrolls sideways [F2].

**Journey 2 — Sam works keyboard-only with screen reader.** Focus lands in new-todo input; screen reader announces label [F1]. Types todo, presses Enter; item added, focus returns to input, counter announcement follows [Existing + F1]. ArrowDown reaches list; Space completes focused item; completion announced [F3 + F1]. Enter edits; Escape cancels; focus returns [F3]. Delete removes; focus moves to next item [F3 + F1].

**Journey 3 — Alex learns shortcuts.** Double-clicks todo to edit (mouse path still works) or uses Enter on focused item [Existing + F3]. Presses `?`; help dialog lists shortcuts; Escape closes, restores focus [F3]. Reads same list in `app-spec.md` and example README [F3].

Mouse and touch interaction remain fully supported — features add paths, they do not replace existing ones.

### 6.10 Wireframes

**Baseline layout [Existing]:**

```
+----------------------------------------------------+
| todos                                              |
| [ What needs to be done?                        ]  |
| [v] Toggle all                                     |
| [ ] Buy milk                              ( x )    |
| [x] Feed the cat                                   |
| 1 item left    All | Active | Completed  Clear completed |
+----------------------------------------------------+
```

**Responsive layout [F2]:**

Desktop (>900px): as baseline. Mobile (<600px): stacked, larger targets.

```
Mobile:                Tablet (600–900px):
+----------------+   +--------------------------+
| todos          |   | todos                    |
| [ What needs   |   | [ What needs to be done? ]|
|   to be done? ]|   | [v] Toggle all           |
| [v] Toggle all |   | [ ] Buy milk       ( x ) |
| [ ] Buy milk   |   | [x] Feed the cat         |
|     ( x )      |   | 1 item left              |
| [x] Feed cat   |   | All Active Completed     |
| 1 item left    |   | Clear completed          |
| All            |   +--------------------------+
| Active         |
| Completed      |
| Clear completed|
+----------------+
(Tap targets ≥48px; no horizontal scroll)
```

**Accessibility annotations [F1]:**
- Header: banner; new-todo input label "New Todo Input", autofocus
- Main: toggle-all checkbox + visible label; list = list/listitem; delete button `aria-label="Delete todo"`; focused item has visible focus outline
- Footer: counter `aria-live="polite"` ("1 item left"); filter links with `aria-current` on selected; clear-completed hidden when count = 0

**Keyboard help dialog [F3]:**

```
+----------------------------------------------------+
| Keyboard shortcuts                          (Esc)  |
|  Enter            Add todo / edit focused item     |
|  Esc              Cancel edit / close this help    |
|  ↑ / ↓            Move between todos               |
|  Space            Mark focused todo complete       |
|  Delete           Delete focused todo              |
|  ?                Show / hide this help            |
|  Tab / Shift+Tab  Move through header, list, footer|
+----------------------------------------------------+
```

### 6.11 Milestones and implementation timeline

Indicative 14-week plan. Prioritisation order: Accessibility → Responsive → Keyboard-Centric.

| Milestone | Weeks | Deliverable | Exit check |
|-----------|-------|-------------|------------|
| M0 — Baseline audit | 1–2 | Audit maintained examples against WCAG 2.1 AA, responsive, keyboard support | Audit report; scope confirmed per framework |
| M1 — Spec & shared assets | 3–4 | Update `app-spec.md`; shared CSS breakpoints and focus styles; draft axe/viewport/keyboard tests | Spec merged; CSS version published |
| M2 — Pilot examples | 5–8 | Implement F1–F3 in React and vanilla JS reference examples; validate focus rules and shortcuts | Pilot passes new checks; no FR-E regressions |
| M3 — Rollout to maintained set | 9–12 | Port to Vue, Svelte, Angular, Preact, Lit, React Redux | All maintained examples pass shared spec |
| M4 — Docs & site | 13 | Update per-example READMEs, homepage notes, shortcut help text; label legacy examples as historical | Docs match implemented behaviour |
| M5 — Release | 14 | Version bump; changelog; `npm run test:all` full pass on maintained set | Release published; metrics baselined |

### 6.12 Success metrics and KPIs

| KPI | Target | Measurement |
|-----|--------|-------------|
| Accessibility violations | 0 critical axe violations on maintained examples | axe-core in Cypress; Lighthouse accessibility ≥95 |
| Keyboard task completion | 100% of core actions keyboard-only | Cypress keyboard scenarios; manual test script |
| Keyboard efficiency | ≥20% faster add/edit vs mouse-only | Timed usability test, 5–8 participants |
| Responsive correctness | No horizontal scroll at 320/768/1440px; targets ≥48px on mobile | Automated viewport checks; Lighthouse mobile +15% |
| Behavioural consistency | 100% pass of existing Cypress spec on maintained examples | `npm run test:all` |
| User satisfaction | ≥70% of test users use ≥1 shortcut; positive feedback from ≥2 assistive-tech testers and ≥3 mobile users | Post-test survey/interviews |
| Adoption signal | No drop in example test pass rate | GitHub issue/PR tracking (qualitative) |

### 6.13 Acceptance criteria

**AC-F1 — Accessible TodoMVC accepted when:**
1. Every interactive element has correct accessible name, role, state in all maintained examples.
2. All core actions completable keyboard-only; logical focus order; visible focus indicator at all times.
3. Focus moves per FR-A3 after add/edit/delete/toggle.
4. Counter and filter changes announced via live region.
5. axe-core reports zero critical violations; Lighthouse accessibility ≥95.
6. No existing behaviour (FR-E1–E8) broken.

**AC-F2 — Responsive TodoMVC accepted when:**
1. No horizontal scrolling at 320px, 768px, 1440px in all maintained examples.
2. Touch targets ≥48px; text readable at mobile width without zooming.
3. Counter, filters, clear-completed usable at every breakpoint.
4. Desktop appearance and behaviour unchanged.
5. Automated viewport checks pass in Chrome, Firefox, Safari emulation.

**AC-F3 — Keyboard-Centric TodoMVC accepted when:**
1. Enter, Escape, ArrowUp/Down, Space, Delete, `?` perform FR-K1–K5 identically in all maintained examples.
2. Focus follows FR-A3 after every shortcut-initiated action.
3. No browser/OS default shortcut overridden; page does not scroll on Space/Arrows when list focused.
4. Shortcut help (`?`) accessible, dismissible with Escape, returns focus to invoking element.
5. Shortcuts documented identically in `app-spec.md`, example READMEs, help dialog.
6. Mouse and touch paths unchanged.

**Release-level:** `npm run test:all` passes for maintained set; `app-spec.md` and READMEs match shipped behaviour; legacy examples explicitly labelled historical.

### 6.14 Risks, assumptions, and dependencies

**Risks:**
- Implementation diverges across 7+ frameworks (High) — mitigated by spec-first, pilot then rollout, shared Cypress checks.
- Shared CSS change breaks an example (Medium) — version `todomvc-app-css`; per-example verification.
- Lit shadow DOM defeats automated checks (Medium) — documented exceptions; manual test script.
- Shortcut conflicts with framework/browser behaviour (Medium) — conservative key set; conflict audit per framework.
- Over-eager ARIA harms screen-reader experience (Medium) — native semantics first; real screen-reader testing.
- Volunteer maintainer capacity (Medium) — phased milestones; pilot-proven patterns.

**Assumptions:**
- TodoMVC remains backend-free; no accounts, server sync, new network dependencies.
- Modern evergreen browsers are support target.
- Several modern examples intentionally in-memory only; persistence not unified/required.
- Shortcut set acceptable to maintainers; no conflict with framework conventions.
- `todomvc-app-css`/`todomvc-common` can be updated and re-versioned.

**Dependencies:**
- Shared packages: `todomvc-app-css`, `todomvc-common`.
- Tooling: Node ≥20.19.0, npm scripts (Vite/Webpack/Angular builders), Cypress 15 via `cypress.config.js`, Express test server (`tests/server.js`, port 8000).
- Spec and tests: `app-spec.md` contract; `cypress/e2e/spec.cy.js` and `tests/cya.js` harness extended for F1–F3.
- People/process: framework-knowledgeable contributors per example; ≥2 assistive-technology testers for validation.

---

## 7. Code0 usage examples (5)

| # | What I asked | What Code0 helped with | What I independently verified |
|---|--------------|------------------------|-------------------------------|
| 1 | Find the TodoMVC repository | Located it on disk via `dir` shell search after `code0__list_repositories` showed no indexed repos | Confirmed path by listing directories with `list_dir` |
| 2 | Explore repo structure and read key docs | Used `read_file` on `readme.md`, `index.html`, `app-spec.md`, `package.json` | Cross-checked findings against spec text and package scripts |
| 3 | Trace React example add/edit/complete/delete flow | Read `app.jsx`, `reducer.js`, `constants.js`, `header.jsx`, `input.jsx`, `item.jsx`, `main.jsx`, `footer.jsx` | Independently traced action dispatch and reducer transitions |
| 4 | Verify persistence behaviour | Ran `search` for `localStorage` in `examples/react/` | Result: no matches; confirmed in-memory only; cross-checked with `tests/README.md` (`noLocalStorageCheck` includes `react: true`) |
| 5 | Understand the test suite | Read `tests/README.md` and `cypress/e2e/spec.cy.js` | Verified framework parameterisation, localStorage skip logic, Lit shadow-DOM caveat (documented) |

All Code0 findings that I could check against file contents were verified against the actual files. Where Code0 had no indexed data (org index empty), I used local file tools.

---

## 8. UX review and findings

Based on a code review of the **React example** (`examples/react/`).

### Verified usability problems
| ID | Problem | File:Line |
|----|---------|-----------|
| V1 | Escape does not cancel an edit | `input.jsx:13-26`, `item.jsx:21-31` |
| V2 | Row controls remain visible during edit (spec says hide) | `item.jsx:34-61` |
| V3 | No data persistence (spec requires `localStorage`) | No `localStorage` in `examples/react/`; `app.jsx:11` |
| V4 | No focus management after actions | No focus calls |
| V5 | No ARIA live region for counter/filter | `footer.jsx:17`, `18-28` |
| V6 | No keyboard shortcuts for nav/toggle/delete | No handlers in `item.jsx`, `main.jsx` |

### Verified accessibility concerns
- No `aria-live` region for counter/filter changes
- Filter links lack `aria-current`/`aria-selected` (only CSS class `selected`)
- Item checkbox has no accessible name
- Generic `aria-label`s ("New Todo Input", "Edit todo")
- Destroy button has only `aria-label="Delete todo"` (could include todo title)

### Task experience summary (verified)
- **Create:** Enter works; trim and empty-check correct (`input.jsx:15-19`); input clears (`input.jsx:23`); blur loses text (no `onBlur` on new-todo input)
- **Edit:** Double-click enters edit mode; save on Enter/blur; empty trimmed title deletes (`item.jsx:21-31`); Escape does nothing
- **Complete:** Checkbox toggles `completed`; class `completed` applied (`item.jsx:41`, `reducer.js:53-54`, `item.jsx:34`)
- **Delete:** Destroy button dispatches `REMOVE_ITEM` (`item.jsx:13`, `reducer.js:51-52`)

Five practical UX improvements identified:
1. Escape-to-cancel edit (fixes V1)
2. Hide row controls during edit (fixes V2)
3. Focus management after actions (fixes V4)
4. ARIA live region for counter/filter (fixes V5)
5. Keyboard shortcuts — ArrowUp/Down, Space, Delete, Enter edit, `?` help (fixes V6)

### Measurable UX success metrics
- Escape cancels edit: 100% of edit sessions restore original title and exit edit mode (Cypress test)
- Row controls hidden during edit: 100% of edit sessions — toggle/label/destroy not visible while edit input shown
- Focus management: after add → focus returns to input; after edit cancel/save → focus returns to row; after delete → focus moves to next row or input
- ARIA live region: counter text announced within 100ms of change
- Keyboard-only task completion: 100% of core tasks completable without mouse

---

## 9. Code0 strengths and limitations

### Strengths
- **Local file tools are fast and accurate** — see uncommitted working tree; no index lag.
- **Agent orchestration available** (not needed in this session).
- **Work planning framework** exists for larger changes.
- **Memory/skills system** for continuity across sessions.

### Limitations observed
- **Organisation index empty** — `code0__list_repositories` returned none; cross-repo tools could not be used for this repository.
- **No test execution** — `run_command` requires per-command approval; no `npm install`, `npm run build`, or `npm test` was run.
- **Plan submission not exercised** — would require writing to `C:\Users\ASUS\.code0\plans/` and calling `code0__code0_plan_submit`.
- **Code0 index does not see uncommitted work** (per system prompt) — but local tools did see uncommitted changes.

### Recommendations for improving Code0
1. Auto-index local checkouts when a folder is opened.
2. Batch `run_command` approvals (e.g., `npm install && npm test` in one prompt).
3. Surface index freshness more prominently.
4. Integrate axe-core/Lighthouse for automated a11y checks.
5. Make memory/skills features more discoverable.
6. Include a filled-in plan template example.

---

## 10. Conclusion and personal learning

### What I did in this session
Located the TodoMVC repository on disk, read the spec/homepage/package files, explored two implementations (React and vanilla JS), verified missing persistence (no `localStorage`), traced the React add/edit/complete/delete flow, identified 10 improvement opportunities, prioritised them, wrote three feature proposals, produced a complete PRD (personas, user stories, requirements, journeys, wireframes, milestones, metrics, acceptance criteria, risks, dependencies), and conducted a UX review distinguishing verified problems from potential improvements.

### Key learnings
- The spec (`app-spec.md`) is the single source of truth; deviations (e.g., missing persistence in React, missing Escape handling) are easy to spot.
- Shared packages (`todomvc-app-css`, `todomvc-common`) amplify changes — one fix can benefit all 7 maintained examples at once.
- Accessibility is often an afterthought, even in a teaching/reference project.
- Code0's local file tools were the reliable path because the organisation index was empty; they see uncommitted working tree.

### Items requiring personal confirmation
- The 14-week timeline is an estimate; actual velocity unknown.
- Success metric targets (e.g., "≥20% faster") are benchmarks, not measured values.
- The PRD exists in this chat only; it was not submitted via `code0__code0_plan_submit`.
- No build/test was executed.

---

## Verification note

All findings above are based on direct reads of repository files at `C:\Users\ASUS\Downloads\todomvc-master/todomvc-master`. No source-code files were modified. No build or test commands were executed. Metrics and targets are proposed benchmarks, not measured results. Some locations (scratch workspace) are outside repository checkouts and CodeZero refused writing there; this report was produced as chat output.
