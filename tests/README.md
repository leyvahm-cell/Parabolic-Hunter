# Page tests

Each `*.test.html` loads `../index.html` in an iframe and prints `N passed,
M failed` in `#sum`. Serve the repository root over HTTP: the suites
`fetch()` JSON fixtures, and that fails from `file://`. For example:

    python -m http.server 8765 --bind 127.0.0.1

then open `http://127.0.0.1:8765/tests/size.test.html`.

## Use a fresh browser profile for EACH file

The suites adopt state documents with far-future `as_of` dates (2200 to 2600)
so that the document under test is always the newest. The page caches the
newest document in `localStorage`, and it refuses any document older than the
one it holds. If the suites share one profile, one file's leftover document
blocks the next file's documents.

**Symptom: `size.test.html` reports 68 passed, 28 failed (before 2026-12-17's
change; the counts move with the suite).** The failures are the three intraday
close-copy checks and every ACTION check. `closecopy.test.html` can also show
2 false failures. These are not page bugs. Rerun each file in its own profile
and they pass.

Headless, one profile per file (Chrome; Edge takes the same flags):

    chrome --headless=new --user-data-dir=<new empty dir per file> \
           --virtual-time-budget=30000 --dump-dom http://127.0.0.1:8765/tests/<file>

Read the result from the `#sum` element: `id="sum"[^>]*>[^<]*`. The states
and stretch suites style that element, so match the attributes too. They also
need the longer time budget.

In a normal browser, use a private window per file, or clear this site's
storage between files.
