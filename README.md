# harborview-site

The static site of Harborview Clinic (four pages in `site/`, no build step, plain HTML and CSS). Last month a form change shipped with the validation removed and nobody noticed for a week; the marketing team edits the pages by hand.

- `site/`: the pages, deployed to GitHub Pages from `main`.
- `playwright.config.js`, `scripts/snapshot.mjs`: a teammate set up Playwright and a screenshot script last week, but there are no tests and nothing runs in CI.
- `tests/smoke.spec.js`: the smoke tests (added in this task).
- `screenshots/`: refreshed nightly from the live site and shown below.

## Live site, captured nightly

![Home](screenshots/home.png)
![Services](screenshots/services.png)
![Book an appointment](screenshots/book.png)
