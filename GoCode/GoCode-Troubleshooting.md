# Troubleshooting

## My indented lines do not run
- Ensure you used **tab characters**, not spaces. Only tabs are counted.
- Remember that `if=` unlocks **one** deeper level (`current + 1`). Lines indented further will be skipped.

## Button does nothing
- Confirm the parent window **exists** (create it first).
- The last parameter of `button=` is the **target line number**; make sure it points to a valid line.

## `save=` / `load=` fail
- Did you call `regprog=YourApp` before saving/loading?
- Check storage path: `0:\content\prf\<ProgramName>\<var>.txt`.
- The file holds two lines (`value`, `type=string|int`). Corruption will prevent successful load.

## Colours not changing
- Use the exact colour token names (e.g., `darkmageneta` as per current implementation).

## Integer parsing errors
- `int name = value` must be a valid integer literal. Errors are printed to the GoOS console.
