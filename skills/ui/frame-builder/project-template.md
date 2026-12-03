# <Project> design file

Rules for the design file of this repo. Screens are designed with the `frame-builder` skill; this file holds the project-specific details it defers to. It lives at `design/CLAUDE.md`, versioned with the repo.

## File and pages

- One file: `design/<project>-design.<fig|pen>` (tool: <OpenPencil | Figma | pen.dev>).
- Pages: `00 Foundation`, then one page per module or area of the product (<where the module list lives>), plus `Archivo`.
- `00 Foundation` holds the color variables, type scale, spacing scale and components, taken from the code (<path to tokens, e.g. src/index.css>; <path to shared components>). Build every screen with them; a new component is a pending note. No screen is designed until this page exists.
- Design passes are numbered: "pass 1", "pass 2". Frame names: `<Module> / <Screen> (propuesta)`; flows `F1`, `F2`... per module.

## Sections on a module page, in order

1. **Actual**: screenshots of the current app (<local URL and demo account>). Deleted once the module is approved.
2. **Referencias**: the reference images, one line under each saying what is taken.
3. **Notas de la propuesta**: the brief and the rounds log.
4. **Propuesta**: the chosen variant, every state, desktop and phone.
5. **Flows**: `F1`..`Fn`.

Discarded variants move to the `Archivo` page.

## Tool gotchas

<Fill as they appear: page targeting, where the tool can read images from, save timing, undo scope.>

## Ready for dev

- Approved proposal frames and flows get the status "Ready for dev". Notes, references and headers do not.

## Versioning

- The design file is binary: git cannot merge it. Changes to it go in their own PR, one open at a time.
- Commit the design file when a pass closes, not on every save; each commit stores a full copy.
- Commit subject: `docs(design): <imperative summary>`.
