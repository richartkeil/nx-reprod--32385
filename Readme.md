# Reprod for https://github.com/nrwl/nx/issues/32385

## Steps

- `npm install`
- `nx run scripts:serve` -> Correctly outputs "Test script ran successfully." but does not terminate (as expected).
- `nx run scripts:serve --watch=false` -> Does not output "Test script ran successfully." (unexpected) but does terminate (as expected).

The culprit seems to be some interaction with `date-fns`, as without importing from it, everything works fine.

Using version `21.4.0-beta.12` for `@nx/js` fixes the issue.