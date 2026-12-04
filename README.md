# Incident Drills

Scenario-based interview practice for a Java full-stack role (Java, Spring Boot, Hibernate/JPA, PostgreSQL, Angular, microservices and Kafka), built as production incident simulations.

Each simulation walks through five steps:

1. **Incident**: a ticket with severity, service, environment and the firing alert.
2. **Investigate**: a metric chart, production-style logs and the code with suspicious lines highlighted.
3. **Diagnose**: pick the root cause from four options, with an explanation for each.
4. **Fix**: edit the code in the browser, run checks, get hints, or reveal the reference solution.
5. **Debrief**: a model interview answer, likely follow-up questions and a tie-in to the resume.

All 110 questions are listed. 15 have full simulations so far: Q1, 2, 8, 23, 24, 39, 41, 42, 54, 59, 73, 77, 79, 90 and 91.

## Run it

It's one static file with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **GitHub Pages:** push this repo, then go to *Settings → Pages*, set *Source* to *Deploy from a branch*, choose `main` and `/ (root)`, and save. The site appears at `https://<your-username>.github.io/<repo-name>/`.

Deep links work with a hash, for example `index.html#q54`.

## How it's organised

Everything lives in `index.html`:

| Part | Where |
| --- | --- |
| Styles | `<style>` in the head |
| Buggy code and reference solutions | `<script type="text/plain" data-k="<question>.f<n>">` (buggy file *n*) and `data-k="<question>.s<n>"` (solution) |
| Incident data (tickets, logs, metrics, diagnosis, checks, answers) | `window.DRILL` script block |
| App logic (rail, steps, chart, editor, checks) | last `<script>` block |

## Adding a simulation

1. Add the buggy file(s) as `<script type="text/plain" data-k="<id>.f0">` blocks, and the fix as `data-k="<id>.s0"`. Mark context-only files `ro:1` in the data.
2. Add an entry under `window.DRILL.sims[<id>]` with `summary`, `body`, `alert`, `ask`, `metric`, `logs`, `files`, `hot`, `diag`, `checks`, `ans`, `fu` and `say`, following an existing one.
3. Each check can use `must` (regexes that must match), `not` (must not match), `min: [regex, n]` (at least *n* matches), or `le: [a, b]` (no more matches of *a* than of *b*), plus `f` to target one file and `h` for the hint.
4. Make sure the buggy code fails at least one check and the solution passes all of them.

## Limits

- The checks look for the key pieces of a correct fix. They don't compile or run the code, so a correct but unusual fix can fail. Compare with the reference solution.
- Progress and drafts are saved in the browser's `localStorage`, so they stay on one device and browser.
- Fonts load from Google Fonts; without internet the page falls back to system fonts.
