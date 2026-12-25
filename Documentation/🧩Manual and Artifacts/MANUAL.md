# Power Chain Editor — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to plan the technical power of a room: the board, the breaker circuits on three phases, and the loads. It shows the load, the phase balance and the redundant groups.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- WARNING: This app is a planning aid. A qualified person must check each electrical design before installation.
- Part data needs the BIM library at `/api/bim`.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Power Chain Editor**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Power Chain Editor](../%F0%9F%93%B8Shots/power.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The ten circuits are the sample panel.*

| Area | Contents |
|---|---|
| Top bar | Open, Save Model, Discovered, Save & Return, close |
| Second bar | Add Breaker Circuit, total load, phase unbalance, circuit count |
| Stage | Board summary, phase bars and one row for each circuit |
| Right panel | Circuit inspector and the redundancy audit |

## Operate the app

### Plan circuits

1. Select **Add Breaker Circuit**.
2. Select the circuit row.
3. Type the label, phase, breaker rating, voltage and planned VA.
4. Type a redundant group name for two or more feeds of one device.

### Add loads

1. Select **Add load** and pick parts from the library.
2. Set the own watts or weight only when the unit differs from its part.
3. Plug a load into a breaker or into a PDU load.

### Check the result

1. Read the percent on each row. It is the current against 80 percent of the breaker rating.
2. Read the redundancy audit.
3. Move one feed of a group to a different phase if the audit reports a clash.

### Save and open

1. Select **Save Model** to write the `.json` and `.ifc` files.
2. Select **Open** to read one of them.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The redundancy audit reports a clash | Two feeds of one group share a phase | Change the phase of one feed. |
| A total says it is partial | Some loads have no known value | Give a value, or select a part that declares it. |
| The IFC check reports a missing breaking capacity | No value is declared | Type the value. The app gives no default. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |

## Limits

- The app does not check cable size, fault current or selectivity.
- The audit checks the phase only, not the board or the UPS.
- Unknown values stay unknown. They do not count as zero.
