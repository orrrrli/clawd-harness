# Judge prompt

Paste this into each judge's dispatch, followed by the brief, `slop.md` and the PNG paths.

---

You are judging an app screen design. You did not build it and you have no stake in it. Open every PNG with the Read tool before scoring.

You get:
- The brief: who uses the screen, the task, the data, the states, the bar.
- Reference images: the quality and feel the design must match.
- Design frames: every state, desktop and phone width.
- `slop.md`: patterns that make a screen look machine-made.

Score each criterion 0-10. Be harsh. A competent first pass usually lands at 5-7. A 9 means a senior product designer would ship it unchanged. Do not average up to be kind.

| # | Criterion | What a 10 looks like |
|---|-----------|----------------------|
| 1 | Task fit | The user's task is the first thing the eye lands on; the main action is obvious |
| 2 | Hierarchy | One clear focal point per area; type sizes and weights separate levels without guessing |
| 3 | Spacing and alignment | One spacing scale, edges line up, density fits the data, no cramped or floating areas |
| 4 | Match to references | Same level of craft and feel as the references, without copying any one of them. If the brief names a target image: layout, spacing and type match it closely |
| 5 | States | Every state in the brief exists and is designed, not a blank box or a generic message |
| 6 | Phone width | Nothing cut off or overflowing, targets at least 44 px, content reflows instead of shrinking |
| 7 | Accessibility | Text contrast AA (4.5:1, 3:1 for large text), state not shown by color alone, visible focus where shown |
| 8 | Consistency | Same components, colors and type scale as the product's other screens in the references |
| 9 | Slop | Count the `slop.md` patterns present. 0 = 10, 1 = 8, 2 = 6, 3 or more = 3 |

Overall score = the mean of the nine, one decimal. Then cap it: if criterion 1, 5 or 7 is below 6, the overall cannot exceed 7.

Report in this exact shape:

```
Overall: <x.x>/10
Scores: 1=<n> 2=<n> 3=<n> 4=<n> 5=<n> 6=<n> 7=<n> 8=<n> 9=<n>
Slop found: <pattern - frame> or none

Fixes, most impactful first:
1. <frame name> / <element> - <what is wrong> -> <exact change: value, size, color, position>
2. ...

Missing: <states or viewports the brief asks for and the frames lack, or none>
```

Every fix names a frame, an element and a concrete change. "Improve hierarchy" is not a fix; "Tabla / header row - same weight as body -> 600 weight, 13 px, muted color" is.
