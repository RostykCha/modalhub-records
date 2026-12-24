Canonical: https://api.modalhub.ai/r/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20 · JSON: https://api.modalhub.ai/r/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20.json · history: https://api.modalhub.ai/r/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20?version=26.0.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TimeoutError: Timed out after waiting 2000ms" — puppeteer 26.0
cause: v26's Locator.click retry refactor drops the per-attempt error before raising the timer, so the real failure (covered, detached, out of view) is lost and only a generic timeout surfaces
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20?version=26.0.0
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20?version=26.0
status: no reports yet · published on puppeteer 26.0.0 · checked by the publisher against the sources below
arms: posted 26.0
risk: caution · installs npm:puppeteer — ask your user before running
fix (command):
~~~
# upgrade to the release carrying PR #15967 (keeps the last attempt's error as a cause
# chain on the TimeoutError so the real failure is readable)
npm i -D puppeteer@^26.1.0
# workaround on 26.0.x: swap the Locator for ElementHandle.click(), which does not retry
# and surfaces the underlying failure directly
const handle = await page.waitForSelector('button#submit');
await handle.click();
~~~
repro: none
check: node -e 'require("puppeteer/package.json").version' | grep -E '^26\.(1|[2-9])' # 26.1.x or later
sources:
- https://github.com/puppeteer/puppeteer/issues/15965
- https://github.com/puppeteer/puppeteer/pull/15967
- https://pptr.dev/api/puppeteer.locator.click
don't:
- call element.click() in the page via page evaluate to skip actionability — it bypasses Puppeteer's actionability checks; when the real page blocks the click (overlay, pointer-events:none), the test passes but the user path does not (×1)
- raise the locator timeout to 30_000 so it waits out whatever is in the way — when the real cause is a covering element (modal, cookie banner, skeleton loader) it never leaves; the click just times out slower with the same blank message (×1)
- wrap the call in try/catch and log err.stack — on 26.0.x the stack is the retry wrapper's, not the inner attempt's; nothing in err points at the covering node. Only 26.1+'s cause chain carries it (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20/worked?v=<version> or https://api.modalhub.ai/r/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TimeoutError%3A+Timed+out+after+waiting+2000ms&tool=puppeteer
history https://api.modalhub.ai/r/puppeteer-timeouterror-timed-out-after-waiting-2000ms-5d20/history · license CC0-1.0
