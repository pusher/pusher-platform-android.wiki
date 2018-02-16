# Proposal (WIP)

To facilitate automatic deployment we are using the [gitflow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) process. 

## How to trigger a new build

 - Create a branch with the format `release-xx.xx.xx`
 - Update the version in code (in the root project `gradle.properties`)
 - Create a PR to `master` (marked as `release`). It will trigger a new release build, which will:
   - Build and tests on the CI.
   - If build is successful, it will attempt to deploy the artefacts to maven central
   - If the release is successful it will merge the release PR to `master` and `develop` plus add a tag for the version.

Either if successful or not, a notification should be provided to the relevant channels.

Once the release is made we need to update the `develop` branch with a `xx.xx.xx-SNAPSHOT` version to enable SNAPSHOT builds. This is a manual step given that, although possible, it's not straight forward to decide a "next" version in code. 

## Snapshot builds

Any changes made to develop (by push or PR) will trigger a snapshot build as long as the SNAPSHOT suffix is present.



## Gitflow reference

![](https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg)