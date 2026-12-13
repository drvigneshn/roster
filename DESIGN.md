# Duty Roster Generator — design notes

There was no design doc before the Dec 2026 audit; this records the baseline it derived.

## What it should feel like
A calm, dense, trustworthy admin tool. One person (chief resident) fills it in at a desk once a
month and prints a signed A4 roster. Clarity over decoration: no gradients, glass, or emoji in
controls. Hospital navy is the identity; colour otherwise only carries meaning (batch, Sat/Sun, error).

## Page structure (reading order)
Four tabs (`showTab`): **1 Setup** (section 1 + Setup save/restore row) → **2 People** (2 batches,
3 off the duty pool, 4 DAP) → **3 Rules** (5 end of last month, 6 special instructions, 7 fixed slots,
8 carry-over, 9 check capacity) → **4 Roster** (result message, calendar, summary; empty state before
the first run). The sticky **Generate** bar shows on tabs 1–3 and is the only primary button there;
Generate always lands on Roster. Notices unrelated to a roster run use `toast()`, not `#msg`.
Keep sections numbered; solver messages refer to them by number (`section 1`, `section 4`…).
Doctors are one line each (name, summary of what differs from the batch, Edit, remove); details are
edited in the `#docDlg` sheet. Partial-generation modes live under **Advanced** and show a
"Partial: …" badge next to Generate when on.

## Tokens (`:root` in index.html)
- Colour: `--blue` (primary/brand), `--blue2` (links, secondary button), `--ink`, `--muted`
  (help text, ≥5.5:1 on white), `--line`, `--bg`, `--surface`, `--sat`, `--sun`, `--warn`, `--focus`.
- Batch colours (`BCOLOR`) carry white text, so each must be ≥4.5:1 against white.
- Radii: `--r-sm` 4px (tags, icon buttons), `--r-md` 6px (controls, rows, messages),
  `--r-lg` 10px (cards). Pills use 999px. No other radii.
- Type: `--fs-xs` 11 (floor) / `--fs-sm` 12 / `--fs-md` 14 / `--fs-lg` 16 (section titles) /
  `--fs-xl` 20 (app title). System font stack.

## Rules
- One element = one surface treatment: border OR shadow OR tinted background, not all three.
  Only the sticky Generate bar gets a shadow.
- Anything clickable is a `<button>` (never a span with onclick); every input/select has a label or
  `aria-label` naming the person/batch it belongs to.
- Focus: `:focus-visible` 2px `--focus` ring, never removed.
- Touch: at ≤700px or coarse pointer, controls are ≥44px; desktop controls ≥24px.
- Wide tables (calendar, summary, capacity) live in `.scrollx` so the page never scrolls sideways.
- Help copy says what to do, in one sentence; don't explain the solver.
- Destructive resets confirm first.
- Dialogs: native `<dialog>` + `showModal()` (focus held inside, Esc closes); on close, return focus
  to the control that opened it.
- The factory sample (`defaultState`) must solve fully: check a few months after changing it.
