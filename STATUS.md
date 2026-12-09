# Status: PSPL Proposer
_Updated: 2026-12-09_

**State:** 1.5.1 is live at https://mitchellshen.github.io/pspl-proposer/ with NASA and NSF calls; a security and leakage review on Dec 9 found no code bugs; the board hasn't been published since Oct 24.

## Done recently
- Security and leakage review (#34, report in `docs/security-review-2026-12-09.md`): no code bugs, secrets or proposal text in the history; added hostile-content and leakage tests.
- 1.5.1 (#31): publishing from the site's copy warns that it can trail a new commit (#14), open tabs share unpublished changes, CSV exports keep formula-like cells as text.
- 1.5.0 (#29): NSF calls from Grants.gov, a funder on every call, Anytime calls, a NASA/NSF filter.

## Next
1. Confirm or remove the unconfirmed register rows (#10), then rescore the calls (#11).
2. Prepare the board for the ROSES-27 release (#12).

## Waiting on Mitchell
- From the review (#34): decide whether everything on the board should stay public; turn on "Keep my email addresses private" on GitHub; turn on secret scanning and push protection; add a ruleset that blocks force pushes and deletion of `main`.
- 15 items wait under To review on the live board, including the seven watched NSF programs; someone in edit mode adds the ones that fit and publishes.
- Decide who can publish (#17), and whether the weekly Claude check moves to this board (#9).
- Release tags v1.1.0 to v1.5.1 on GitHub's Releases page (#15); Claude's session can't push tags.

## Known issues
- Two people adding capability rows before either publishes can get the same ID, and one row is lost (#32).
- Changes are ordered by each computer's clock, so a computer with a wrong clock can win or lose a merge it shouldn't.
- Changes to an NSF call already on the board aren't flagged.
- No Content-Security-Policy, and fonts load from Google (low-risk hardening, see the review).

## Run / test
- `python3 test/test_site.py` (Playwright, 124 checks; sections 13 and 14 are the security tests) and `python3 tools/check_board.py`
- GitHub Pages deploys main; the "Check board.json" action checks every push and pull request.
