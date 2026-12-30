# Deal Calculator

One static page, `index.html`: what you pay at CVS and Madewell. No build step, no stored data.

- **This repo is public.** Never put personal details, order numbers, keys or notes about private projects here.
- A push to `main` is live in a few minutes at https://pg116.github.io/deal-calculator/, also inside the Deal Calc tab of Home. This is the only copy.
- Never unpublish the page or archive the repo: the shared link and the tab would break.
- No test suite. After a change, try at least: CVS price `1,234.50`, QTY 1, tax 0, other boxes empty = `$1234.50`; the sample numbers = `$2.74`; Madewell 49.99 at 50% shows the $25 warning, 50.00 does not. The CVS tab must fit 440 x 956 without scrolling.

## Every finished request goes into the journey
- Before the closing message, add one line (Vietnamese, one short sentence per field) to `data/journey-calc.json` in the private `home-hub` folder on the PC, never in this repo. Follow-ups on the same work update the same line.
- How: "Hành trình Deal Calc" in the README of `home-hub`. Then build, commit, publish, and check that the line shows.
