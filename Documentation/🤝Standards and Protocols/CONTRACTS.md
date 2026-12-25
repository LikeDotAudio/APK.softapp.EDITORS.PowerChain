# Contracts — EDITORS.PowerChain

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "powerchain", id, panelName, mainsConfig, mainBreakerAmps, circuits: [{id, number, phase, breakerAmps, volts, label, loadsVA, redundantGroup}], loads: [{id, part, name, circuit, fedBy, rack, watts, heatW, weightKg, powerFactor, parts?}], …}`, native schema `apk.powerchain/1` ([`js/ifc/powerToIfc.js:48`](../../js/ifc/powerToIfc.js#L48), [`js/powerChainModel.js:20`](../../js/powerChainModel.js#L20)).

## Calculations

| Rule | Kept by |
|---|---|
| breaker percent uses 80 % continuous rating | [`js/powerChainModel.js:176`](../../js/powerChainModel.js#L176) |
| unbalance = (max − min) / average of phase VA | [`js/powerChainModel.js:191`](../../js/powerChainModel.js#L191) |
| VA = W / power factor; PF 1 is marked assumed | [`js/powerRollup.js:17`](../../js/powerRollup.js#L17) |
| redundant group clash | [`js/powerChainModel.js:202`](../../js/powerChainModel.js#L202) |

The roll-up is the shared `contracts/src/ifc/rollup.ts`, vendored in `apk-ifc.js`.

## IFC twin

Board, breakers, one `IfcDistributionCircuit` for each circuit, loads typed by the BIM part ([`js/ifc/powerToIfc.js:138`](../../js/ifc/powerToIfc.js#L138), [`js/ifc/ifcToPower.js:54`](../../js/ifc/ifcToPower.js#L54)). `scripts/validate-ifc.py` checks a file.

## HTTP and library

`GET <BIM API>/parts/<maker>/<model>.ifc`, `window.APK_BIM_API` ([`js/partTypes.js:15`](../../js/partTypes.js#L15)). Library picker ([`js/bimLibraryPicker.js:22`](../../js/bimLibraryPicker.js#L22)).

## Config

`config/discovered.json` key `kinds` ([`config/discovered.json:3`](../../config/discovered.json#L3)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `powerchain`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/app.js:304`](../../js/app.js#L304)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |
| 120/208 V three-phase four-wire | sample mains text |
