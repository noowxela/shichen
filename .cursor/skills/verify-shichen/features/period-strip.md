# Twelve-period strip and detail panel

Tapping a period in the strip selects it, moves the wheel and updates the detail panel.

## Sub-features

- `strip-current` on load the current 时辰 is selected.
- `strip-select` clicking another period selects it.
- `detail-update` the detail panel shows that period.

## How to get to it (user POV)

- Click a period in the `十二时辰` strip.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Load.** `node $B goto "$URL/"`, wait 4 s. Exactly one option has `aria-selected=true`.
- **Select.** `node $B click '[role=option][aria-label="午时 …"]'` (read names with `node $B aria`). That option becomes selected, `跟随现在` becomes `aria-pressed=false`, kicker reads `盘上时刻`.
- **Proof.** `node $B aria`, detail panel text, screenshots.

## Gotchas

- The current period depends on local time; do not hard-code which one is selected on load.
