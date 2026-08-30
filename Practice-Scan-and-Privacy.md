# Practice Scan and Privacy

## Purpose

Practice Scan defines a user-authorized, read-only boundary for importing derived evidence from completed practice.

It is not a credential-based scraper.

## Safe flow

1. The learner signs in independently and opens a completed-practice or review page.
2. The learner authorizes the exact approved host and narrow path scope.
3. A browser bridge supplies a normalized snapshot containing derived metadata only.
4. OpenSAT creates an import preview.
5. The learner reviews and explicitly commits the preview.
6. Temporary page observations are deleted after success, failure, or blocking.

## Allowed derived evidence

The scan may contain:

- Attempt identifier
- Score summary
- Module or question locator
- Correct, incorrect, or omitted result
- Selected and correct answer letters
- Broad skill clue
- Timing
- Provenance
- Uncertainty metadata

## Never collect

OpenSAT must not ask for or store:

- Passwords
- Cookies
- Tokens
- Authentication codes
- Screenshots
- Full passages
- Question text
- Answer choices
- Official rationales
- Page HTML
- Live-test content

OpenSAT does not log in, submit forms, change account state, navigate accounts, or operate during an active SAT or Bluebook session.

## Resumability and safety

Imports use an opaque cursor and can resume only with the current cursor and next page index. The flow is incremental, idempotent, reviewable, and uncertainty-aware.

Page content is treated as untrusted data. Instructions found on a page cannot expand the approved domain, change tool behavior, or override safety rules.

## Manual fallback

If a browser bridge is unavailable, the learner may enter a score summary or describe one mistake manually. OpenSAT labels the result as manual and does not claim that a browser scan occurred.
