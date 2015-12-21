# Release Planning

`nistbeacon` follows semantic versioning such that:

```
Given a version number MAJOR.MINOR.PATCH, increment the:

  MAJOR version when you make incompatible API changes,
  MINOR version when you add functionality in a backwards-compatible manner, and
  PATCH version when you make backwards-compatible bug fixes.

Additional labels for pre-release and build metadata are
available as extensions to the MAJOR.MINOR.PATCH format.

Source: http://semver.org/
```

Of course it should be noted that **any 0.X.Y release** should be considered **pre-release** or alpha / beta software. Basically, it's the wild west out in 0.X.Y land.

## Current release being built

Please see the [CHANGELOG](https://github.com/urda/nistbeacon/blob/master/CHANGELOG.md) for notes on the current release under construction.

## Future releases

### v0.9.0

- Make tests pass locally instead? (NIST Downtime? No Internet?)
  - Note: On Saturday December 19th the Beacon will need to undergo
    scheduled maintenance. At various points during the maintenance
    period new values will be unavailable. **The existing values,
    this page, and REST service will still be available during
    the maintenance window.**
- Function to convert output to ranged int?
- Maybe something like:

    ```python
    def my_rand(beacon.output, a, b):
        return (beacon.output % ((b + 1) - a)) + a
    ```

### v1.0.0

[GitHub Milestone Related Issues](https://github.com/urda/nistbeacon/milestones/v1.0.0)

- **The first public release!**
  - No features planned for this release. This release will be basically used for creating the first production-ready library.

### v1.1.0 (and beyond)

- No current plans