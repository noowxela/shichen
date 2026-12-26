# Follow now

`跟随现在` returns the clock to the current time after exploring another hour.

## Sub-features

- `follow-default` pressed on load.
- `follow-off` exploring turns it off.
- `follow-return` clicking it returns to the current period.

## How to get to it (user POV)

- Explore another period or drag the wheel.
- Click `跟随现在`.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Explore.** select another period.
- **Return.** `node $B click-text 跟随现在`. It is `aria-pressed=true` and the kicker reads `此刻`.
- **Proof.** `node $B aria`.

## Gotchas

- Dragging the wheel uses canvas coordinates; the strip is the stable path.
