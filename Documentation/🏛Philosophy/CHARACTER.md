# Character — EDITORS.PowerChain

← [Wiki home](../README.md)

An electrician who prefers to say "I do not know" than to say zero.

## What it cares about

- Unknown stays unknown.
- Declared totals win over sums.
- No invented breaker capacity.

## Its voice

- "- Unknown is unknown, never 0. A total over items some of which are" ([`js/powerRollup.js:12`](../../js/powerRollup.js#L12))
- "- A DECLARED total wins over summing parts. A load (or its BIM part) that" ([`js/powerRollup.js:9`](../../js/powerRollup.js#L9))
- "never a default, so an undeclared one fails apk-av.ids' breaker spec) + Pset_ElectricalDeviceCommon" ([`js/ifc/powerToIfc.js:21`](../../js/ifc/powerToIfc.js#L21))
- "The roll-ups (APK_PowerRollup, APK_RackQuantities) are derived on export and never read back." ([`js/ifc/ifcToPower.js:20`](../../js/ifc/ifcToPower.js#L20))

## Odd choices and scars

- An earlier default breaking capacity was removed; the value is now null until declared (commit f56efa8, ROAD-3598 answer 11).
- A PDU passes its loads' power through, so its own draw counts only when declared ([`js/powerRollup.js:18`](../../js/powerRollup.js#L18)).
- There are two files that call the library: `bimLibraryPicker.js` is the shared picker, under a different name here ([`js/bimLibraryPicker.js:20`](../../js/bimLibraryPicker.js#L20)).
