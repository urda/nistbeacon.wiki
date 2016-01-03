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
  - `NIST_XML_TEMPLATE` should probably be removed from constants and placed into the xml handler as-is.
  - `NIST_KEY_*` should have a docblock or some additional detailing their purpose.
  - `NIST_INIT_RECORD` should be renamed `NIST_INIT_RECORD_JSON` ?
  - `NIST_CER_FILE` and `NIST_RSA_KEY` should probably be pushed into `NistBeaconCrypto`
    ```bash
    $ ack NIST_CER_FILE
    CHANGELOG.md
    131:    - Original CER file as a string: `nist_beacon_constants.py - NIST_CER_FILE`    

    nistbeacon/constants.py
    72:NIST_CER_FILE = (

    $ ack NIST_RSA_KEY
    CHANGELOG.md
    132:    - Original Public Key as a string: `nist_beacon_constants.py - NIST_RSA_KEY`    

    nistbeacon/constants.py
    119:NIST_RSA_KEY = (    

    nistbeacon/nistbeaconcrypto.py
    33:    _rsa_key = RSA.importKey(cn.NIST_RSA_KEY)
    ```

## Future releases

### v1.0.0

[GitHub Milestone Related Issues](https://github.com/urda/nistbeacon/milestones/v1.0.0)

- **The first public release!**
  - No features planned for this release. This release will be basically used for creating the first production-ready library.

### v1.1.0 (and beyond)

- No current plans