# ENGNETWORK v0.3.0 — development preview

This repository is the distribution endpoint for signed ENGNETWORK website updates. The ZIP release asset has not been uploaded yet; this document is not an update package.

## Release setup
- Tag: `v0.3.0`
- Asset: `ENGNETWORK-update-0.2.0-to-0.3.0.zip`
- SHA-256: `844f463f32fdaa9112a32aeb9dda0adc609bef1211a0af27bd232712b1ace226`
- The package is signed using Ed25519; the updater verifies its signature and individual file hashes.
- Upload the signed ZIP unchanged to the GitHub Release. Do not upload the offline installer wrapper, a database, media, credentials, or the private signing key.

## Changes
- Original uploaded download filenames and compact download rows.
- Service solutions and optional audio/video, knowledge center.
- Initial customer/project, invoices, contracts and manual license records.
- Configurable SMS rules and one generic JSON adapter.
- Admin health page, opt-in TOTP, and signed update staging.

## Limitations
This is a test build, not a production-ready release. The Django runtime and migration tests have not been executed in the build environment. The first upgrade from 0.2.0 requires the separate offline installer. The web panel stages updates; local installation is done after the server stops. Production deployment requires a server administrator and database backup.
