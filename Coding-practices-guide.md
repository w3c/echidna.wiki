# /!\ WORK IN PROGRESS -- DO NOT EDIT /!\

## Table contents

- [`eval` is Evil](#eval-is-evil)
- [Tests](#tests)

## `eval` is Evil

- Do not use `eval`.
- `eval` has aliases:
  - Do not use the `Function` constructor.
  - Do not pass strings to `setTimeout` or `setInterval`.

## Tests

- Always provide tests.
- Try to make your tests self-contained. Not doing so can result in unexpected behavior when running tests locally compared to when they are run on the CI instance.

# /!\ WORK IN PROGRESS -- DO NOT EDIT /!\
