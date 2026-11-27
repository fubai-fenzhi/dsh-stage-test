# dsh-stage-test

Test package for verifying npm Trusted Publisher behavior.

- `direct` workflow job runs `npm publish --provenance`
- `stage` workflow job runs `npm stage publish --provenance`

Run the `release-test` workflow manually and check whether a Trusted Publisher configured as
stage-only blocks the direct publish.
