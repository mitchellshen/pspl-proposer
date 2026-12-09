# Security and leakage review: Dec 9, 2026

**Scope.** Version 1.5.1 (commit a5fb32a), reviewed at the maintainer's request. The review covered:

- the page (`index.html`, `app.js`, `style.css`, `assets/`);
- `board.json`;
- `tools/check_board.py` and the CI workflow;
- this repository's history, issues and settings;
- the live site.

The tracking issue is #34.

**Result.** There are no code bugs, no secrets and no proposal text in the history. All 124 checks pass, including the new hostile-content and leakage tests. Four items need the maintainer: what stays public, and three GitHub settings.

## What is public

- Everything in this repository is public. That covers code, `board.json` with its full history, issues, pull requests, commit messages and commit author details.
- The site serves the repository's files, so `board.json`, the README, STATUS.md, the tests and the tools can all be opened at mitchellshen.github.io. The page asks search engines not to index it, but GitHub's own pages for this repository can be indexed.

## What leaves a visitor's browser

| When | To | What is sent |
| --- | --- | --- |
| Page load | the site | Requests for the page, its assets and `board.json` |
| Page load | Google Fonts | Font requests, which reveal the visitor's IP address and the site's origin |
| Check for new calls | science.nasa.gov | The start date of the NASA check, and post IDs |
| Check for new calls | api.grants.gov | Search terms (ROSES, NASA, agency NSF) and listing IDs |
| Publish changes | api.github.com | A read of `board.json`; nothing is written |

Unpublished changes stay in the browser's local storage. They leave it only when someone copies the new board text to publish it, or copies an AI prompt to paste into an assistant of their choice. No credentials or tokens are used anywhere.

## Steps

1. **Git history.** All 12 commits and every file ever tracked were searched for keys and tokens (GitHub, AWS, Anthropic, Slack, private keys). They were also searched for wording that was removed before the board went public in October. Nothing was found.
2. **The public board.** Every free-text field on the calls and capability rows was read. There are no passwords, budgets, or contact details beyond names from the lab's public people page. Scores, next actions and notes are public (finding 1).
3. **Issues, pull requests, comments and commit messages.** No secrets and no proposal plans.
4. **Commit authors.** See finding 2.
5. **`app.js`.**
   - There are no HTML sinks: no `innerHTML`, `insertAdjacentHTML`, `document.write`, `eval` or `new Function`. All text goes in through `textContent` or `setAttribute`.
   - Every link passes through `safeUrl`, which allows only http and https, and opens with `rel="noopener noreferrer"`.
   - NASA and Grants.gov text is parsed with `DOMParser`, which runs no scripts and loads no images, and only its text is kept.
   - AI replies are parsed as JSON. Every field is reduced to plain text, and capability IDs are checked against the register.
   - Calendar files escape their text, and since 1.5.1 CSV exports keep formula-like cells as text.
   - Deep links accept only letters, digits, `-` and `_`.
   - Requests to other sites send no cookies and time out after 25 s.
   - Local storage is read inside `try`/`catch`.
6. **Hostile-content test** (`test/test_site.py`, section 13).
   - Setup: every field of the board, a NASA post, the Grants.gov listings and an AI reply were filled with HTML and script payloads.
   - Exercise: every view and form was opened, calendar and CSV files were exported, and a publish was built.
   - Result: no payload ran, no dialog opened, no element was injected, and no `javascript:` or `data:` link survived. The publish link still pointed at this repository.
7. **Leakage test** (section 14). Every request was recorded during a session that included an unpublished change, a check for new calls and a publish. Only the hosts in the table above were contacted, and the change's text appeared in no request.
8. **Live site.** It is HTTPS only, since github.io is on browsers' HSTS preload list. GitHub Pages sends no Content-Security-Policy or frame headers, and the site can't set them.
9. **Settings and CI.** The workflow's token is read-only. Secret scanning, push protection and Dependabot are off, and `main` has no branch rules (findings 3 and 4).

## Findings

| # | Finding | Severity | Status |
| --- | --- | --- | --- |
| 1 | Everything on the board is public, including scores, next actions and notes | Depends on the lab | Maintainer decision |
| 2 | A personal email address is in the author or committer details of six commits | Medium | Maintainer setting |
| 3 | Secret scanning and push protection are off | Medium | Maintainer setting |
| 4 | `main` can be force-pushed or deleted | Low | Maintainer setting (#17) |
| 5 | No Content-Security-Policy | Low | Not done; defense in depth only |
| 6 | Google Fonts sees visitors' IP addresses | Low | Not done |
| 7 | The workflow uses `actions/checkout` by version tag, not commit SHA | Low | Not done |
| 8 | Unpublished changes stay in the browser on a shared computer | Low | Use Discard before leaving one |

1. **Board content.** Anyone can read the calls the board weighs, their fit scores, next actions and notes, and the capability register. The history keeps every earlier version. The options are:
   - keep the board public, as decided in October;
   - move scores, next actions and notes somewhere private;
   - host the board privately. On GitHub's Free and Pro plans, Pages sites are always public.

   Text removed later stays in the history unless the history is rewritten.
2. **Commit email.** Six commits show the address, all made through the maintainer's GitHub account. Five show it as author: one web edit, plus four squash merges, the last of which (#35) added this report. One shows it as committer: the rebase merge of #36. Every merge made through the account records the address, as author or committer, whichever merge method is used. To stop this, turn on "Keep my email addresses private" and "Block command line pushes that expose my email" in GitHub's email settings; later commits then use the noreply address. Until then, each merge through the account adds the address again. Existing commits keep it unless the history is rewritten.
3. **Secret scanning.** In the repository's Settings, under Advanced Security (Code security on some accounts), turn on secret scanning (Secret Protection) and push protection. No secrets are in the repository today; this catches a token pasted into `board.json` or an issue later.
4. **Branch rules.** Under Settings → Rules → Rulesets, add a ruleset for `main` that restricts deletions and blocks force pushes. Requiring pull requests is the separate question in #17.
5. **CSP.** A `<meta>` Content-Security-Policy would limit scripts to the site and connections to the hosts above, so a future injection bug could neither run nor send data out. It needs the two inline `onerror` handlers in `index.html` moved into `app.js`.
6. **Google Fonts.** Self-hosting the three font families would remove the only request a visitor makes on page load to a host other than the site.
7. **Action pinning.** Pin `actions/checkout` to a commit SHA, and add `persist-credentials: false`.
8. **Shared computers.** Unpublished changes stay in that browser's local storage until they're published or discarded.

Known data-integrity bug, not a security issue: #32.

## How to re-run

- `python3 test/test_site.py` runs 124 checks; sections 13 and 14 are the security tests.
- `python3 tools/check_board.py`
- `git log --all -p -- . ':(exclude)docs' | grep -nE "ghp_|github_pat_|AKIA|BEGIN [A-Z ]*PRIVATE KEY|sk-ant|xox[abp]-"` scans the history for keys; it should print nothing. The `docs` folder is left out because this report quotes the patterns.
