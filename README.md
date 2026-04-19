# Product Craft Engineering Gists

Snippets for the quality layer users actually feel — accessibility, mobile, testing patterns, and UI techniques that are harder to find in the docs than they should be.

---

## Accessibility (WCAG / a11y)

| Gist | What it shows |
|------|---------------|
| [WCAG contrast ratio](https://gist.github.com/nehasriva/19b8908f15a9b9f2cd6a1dab5e736a2b) | W3C luminance formula; AA/AAA compliance; severity by distance from threshold; auto-generated compliant color pairs |
| [Accessibility fix dispatcher](https://gist.github.com/nehasriva/27ac76db61701cd04213548ce3844b2f) | Violation-type → fix generator map; structured before/after code with WCAG refs; phased implementation plan |
| [Multi-agent accessibility pipeline](https://gist.github.com/nehasriva/641f99f62d2f797b1d1d4b6903bc40a0) | `Promise.allSettled` fan-out for 5 parallel audit agents; partial failure handling; serial fix/validate phases |
| [Playwright accessibility site crawler](https://gist.github.com/nehasriva/ba272f9e1038f24db0b92cb361368bf2) | Single `page.evaluate()` for all element counts; page-type classification; priority scoring |

---

## SwiftUI & iOS

| Gist | What it shows |
|------|---------------|
| [SwiftUI accessibility — three patterns](https://gist.github.com/nehasriva/5157671556e946558616fe548d9763c3) | `accessibilityRepresentation` replaces custom control semantics without visual changes (the two-line alternative to 40 lines of trait wiring); `.combine` merges card sub-elements into one VoiceOver focus stop; `@ScaledMetric` + `reduceMotion` for motion-safe Dynamic Type layouts |
| [SwiftUI testing — Swift Testing + @Observable mocks](https://gist.github.com/nehasriva/6215d7a6f3c253fb3749bb5abac4494e) | `@Test` / `@Suite` / `#expect` / `#require` (Swift Testing, Xcode 16+); `@Observable` mock with no Combine or protocol sprawl; parameterised tests via `@Test(arguments:)`|

---

## React Native & Mobile

| Gist | What it shows |
|------|---------------|
| [useSnapSheet — Reanimated 3 bottom sheet](https://gist.github.com/nehasriva/f82ae49ddc6d83b9b57fef0abe4b42cd) | Entire gesture chain (pan, velocity clamping, snap-point resolution) in one hook; velocity-projected snap selection feels more natural than nearest-at-rest |
| [useDeepLink — cold-start + warm unified](https://gist.github.com/nehasriva/8093270e8c2c352bf9df9018611ce136) | `getInitialURL` (cold) and `addEventListener` (warm) unified into one hook; avoids the silent link-drop that happens when you only handle one path |
| [Playwright mobile test helpers](https://gist.github.com/nehasriva/7d752769af645d73c692fe66dfc21fe8) | `simulateSlow3G` via route interception (the actual workaround); `tapAndWait` with `Promise.all` to avoid races; per-device screenshot diff thresholds |

---

## Data Visualisation

| Gist | What it shows |
|------|---------------|
| [Radial time-series — D3 polar rings](https://gist.github.com/nehasriva/f0c642bacb09fbb2d563ee4217606f73) | Yearly data wrapped around a circle so seasonality and year-over-year change are visible at once; translucent layered arc rings; smooth update transitions |

---

## Languages & Patterns

| Gist | What it shows |
|------|---------------|
| [Ruby 3.x pattern matching](https://gist.github.com/nehasriva/5829437f00ed54dbac71b4ffb192fe83) | Nested hash deconstruction with type guards and pin operator; `deconstruct_keys` on value objects; find pattern `[*, shape, *]` for array search |

---

## Productivity Tools

| Gist | What it shows |
|------|---------------|
| [Conditional question flow — graph traversal](https://gist.github.com/nehasriva/1ac3aa3290e40324d4219d4717dcf409) | Each question owns its routing; `conditionalLogic` predicate hides questions without UI branching code |
| [ICS + Google Calendar events from form answers](https://gist.github.com/nehasriva/888cd5afce8462aa2ef547ffe6a02df9) | Generate `.ics` files and Google Calendar deep links with RRULE from structured questionnaire answers |

---

## By Language

| Language | Gists |
|----------|-------|
| **JavaScript** | WCAG contrast ratio · A11y fix dispatcher · A11y pipeline · A11y site crawler · Radial time-series D3 · Playwright mobile helpers |
| **TypeScript** | RN snap sheet hook · RN deep link hook · Conditional question flow · ICS calendar export |
| **Swift / SwiftUI** | Accessibility patterns · Swift Testing + @Observable mocks |
| **Ruby** | Pattern matching (3.x) |

---

## Tags

`accessibility` `wcag` `a11y` `voiceover` `aria`
`swiftui` `swift-testing` `observable` `dynamic-type` `reduce-motion` `ios`
`react-native` `reanimated` `gesture-handler` `snap-points` `deep-link`
`playwright` `mobile-testing` `d3` `polar-chart` `data-viz`
`ruby` `pattern-matching` `typescript` `javascript` `ics` `calendar`

