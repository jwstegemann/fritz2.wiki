## in fritz2
1. ensure, all PRs are merged
2. create a new release-branch (e.g. `version/1.0-RC78`)
3. set new version in `build.gradle.kts` (e.g. `version = "1.0-RC78"`) and push this change
4. draft a release-note
5. publish release-note on release-branch
6. check binaries in Sonatype Repo (MavenCentral)

## in fritz2-templates
7. adjust fritz2-version