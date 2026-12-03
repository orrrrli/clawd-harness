# UI

Design and motion skills. `frame-builder` and `frame-to-code` install with every stack; the other two are for native iOS apps and install with `--stack=ios`.

- **[frame-builder](./frame-builder/SKILL.md)**: the standard loop for designing a screen in a design file. Data contract from a read-only `software-architect`, references, brief, three variants with every state, the user picks, independent judges score until a quality bar, then hand-off as ready for dev. Also takes frames already drawn as its starting point.
- **[frame-to-code](./frame-to-code/SKILL.md)**: implements frames marked ready for dev. Visual screen alone first, judged against the frames by independent judges until a quality bar, then the real data wiring, then tests, one review and a PR with frame vs app screenshots. Animation phase pending.
- **[apple-design](./apple-design/SKILL.md)** — Apple's rules for static iOS screens: materials and depth, text styles and Dynamic Type, accessibility variants, and the eight design principles. For designing or reviewing a screen in a design tool.
- **[swiftui-motion](./swiftui-motion/SKILL.md)** — Build motion in SwiftUI (iOS 17+) in the order that decides whether it feels right: gate, purpose, API, spring, interruption, drag handoff, haptics, Reduce Motion.

## Sources

Both skills are adapted from [emilkowalski/skills](https://github.com/emilkowalski/skills)
(MIT, commit `e8a175d`, read 2026-10-09). Each file's Source section says what changed.

| Upstream skill | Taken | Left out, and why |
|----------------|-------|-------------------|
| `apple-design` | Sections 12, 14, 15, 16 into `apple-design`; sections 1-11 and 13 into `swiftui-motion` | Section 17 (process): advice, not a check. Every CSS and JS example: replaced with iOS equivalents |
| `animate` | Build sequence, gate tables, never-ship list into `swiftui-motion` | Tool table (CSS, WAAPI, Motion), cubic-bézier tokens, hover gating: web only. `RECIPES.md`: web components |
| `animate-expo`, `mobile-native`, `emil-design-eng`, the animation review and audit skills | Nothing | Built for React, React Native or the browser |
