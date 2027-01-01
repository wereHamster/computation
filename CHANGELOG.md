# computation

## 2.1.5

### Patch Changes

- **Include README and LICENSE in the published package** ([#606](https://github.com/wereHamster/computation/pull/606)) - Releases are now also created and published automatically when the version changes.

## 2.1.4

### Patch Changes

- **Add explicit types and import conditions to exports** ([#495](https://github.com/wereHamster/computation/pull/495)) - This improves TypeScript IntelliSense and module resolution for modern build tools.

## 2.1.0

### Minor Changes

- 4c48c77: Explicitly allow Computation function to return Pending sentinel

  Previously we did not explicitly allow the Computation function to return the Pending sentinel.
  Though most of the code already handled that case correctly.
  This change makes the typing around the Computation function more accurate.

- c230ed9: Simplify fmap implementaton

  The callback invoked by .then() does not need to handle the Pending case.
  That is done automatically inside .then() already.
