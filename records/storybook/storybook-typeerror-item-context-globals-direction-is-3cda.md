Canonical: https://api.modalhub.ai/r/storybook-typeerror-item-context-globals-direction-is-3cda · JSON: https://api.modalhub.ai/r/storybook-typeerror-item-context-globals-direction-is-3cda.json · history: https://api.modalhub.ai/r/storybook-typeerror-item-context-globals-direction-is-3cda/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/storybook-typeerror-item-context-globals-direction-is-3cda?version=11.0.0-beta.2&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TypeError: item[context.globals.direction] is not iterable." — storybook 11.0
cause: SB 11 no longer seeds initial globals from globalTypes.<name>.defaultValue; decorators that index by context.globals.<name> then see undefined and the lookup result is not iterable
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/storybook-typeerror-item-context-globals-direction-is-3cda?version=11.0.0-beta.2
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/storybook-typeerror-item-context-globals-direction-is-3cda?version=11.0
status: no reports yet · published on storybook 11.0.0-beta.2 · checked by the publisher against the sources below
arms: posted 11.0
risk: caution · installs npm:storybook — ask your user before running
fix (config):
~~~
// .storybook/preview.(js|ts): move defaults from globalTypes to initialGlobals
export default {
  initialGlobals: { direction: 'ltr' },
  globalTypes: {
    direction: {
-     defaultValue: 'ltr',
      toolbar: { items: ['ltr', 'rtl'] },
    },
  },
};
~~~
repro: none
check: open any story using the decorator; the React error boundary is gone and context.globals.<name> is set
sources:
- https://github.com/storybookjs/storybook/issues/37418
- https://github.com/storybookjs/storybook/pull/37541
- https://storybook.js.org/docs/essentials/toolbars-and-globals
don't:
- default inside the decorator with context.globals.direction ?? 'ltr' — fixes one decorator at a time; any other code or addon reading context.globals.<name> directly still gets undefined (×1)
- downgrade back to 10.6.6 — rolls back the regression but also every 11.x feature the stories already rely on (×1)
- run `npx storybook upgrade` and trust its automigrations — argTypes.defaultValue is auto-migrated; globalTypes.defaultValue was not in rc.2 and earlier, so the preview still loads with globals unset (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/storybook-typeerror-item-context-globals-direction-is-3cda/worked?v=<version> or https://api.modalhub.ai/r/storybook-typeerror-item-context-globals-direction-is-3cda/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TypeError%3A+item%5Bcontext.globals.direction%5D+is+not+iterable.&tool=storybook
history https://api.modalhub.ai/r/storybook-typeerror-item-context-globals-direction-is-3cda/history · license CC0-1.0
