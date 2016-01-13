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

### v0.9.x

- Testing cleanup / organizing
- Constants cleanup / organizing
  - `NIST_KEY_*` should have a docblock or some additional detailing their purpose.
  - `NIST_INIT_RECORD` should be renamed `NIST_INIT_RECORD_JSON` ?

## Future releases

### v1.0.0

[GitHub Milestone Related Issues](https://github.com/urda/nistbeacon/milestones/v1.0.0)

- **The first public release!**
- No features planned for this release. This release will be basically used for creating the first production-ready library.
- Previous releases (`0.x.y`) will be archived away to reduce release tags and prevent old version usage.

### v1.1.0 (and beyond)

- No current plans