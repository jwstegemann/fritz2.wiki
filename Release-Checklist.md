## in fritz2
1. ensure, all PRs are merged
2. close appropriate milestone(s)
3. create a new release-branch (e.g. `version/1.0-RC78`)
4. set new version in `build.gradle.kts` (e.g. `version = "1.0-RC78"`) and push this change
5. draft a release-note
6. publish release-note on release-branch
7. check binaries in Sonatype Repo (MavenCentral)

## in fritz2-templates
8. adjust fritz2-version