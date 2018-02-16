# Proposal (WIP)

## How to trigger a new release

 - Update the version in code (in the root project `gradle.properties`) on `master`
 - Create a tag with the format `xx.xx.xx`. This will trigger a new release build, which will:
   - Build and tests on the CI.
   - If build is successful, it will attempt to deploy the artefacts to maven central
   - If the release is successful it will merge the release PR to `master` and `develop` plus add a tag for the version.

Either if successful or not, a notification should be provided to the relevant channels.

Once the release is made we need to update the `master` branch with a `xx.xx.xx-SNAPSHOT` version to enable SNAPSHOT builds. This is a manual step given that, although possible, it's not straight forward to decide a "next" version in code. 

## Snapshot builds

Any changes made to master (by push or PR) will trigger a snapshot build as long as the SNAPSHOT suffix is present.
