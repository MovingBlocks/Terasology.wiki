This is guide for maintainers to explain how the [CI/CD pipeline](http://jenkins.terasology.io/teraorg/job/Terasology/job/Modules/) for modules in the [Terasology :octocat: ](https://github.com/Tearsology) organization works, and what steps should be taken to release a new version of a module. 

## CI/CD Setup

Modules in the [Terasology :octocat: ](https://github.com/Tearsology) organization follow a **two-branch setup** with `master` and `develop`. Commits to these branches are automatically build and published to our [Artifactory], either as release or as snapshots.

### Branches

- **`master`** • the _release_ branch 
  > In the current state, modules only evolve forward and are not tied to a support or maintenance window. There is only a single track for releases (e.g., no bug fixes or patches on older releases). The release branch is infrequently updated with the latest state from the develop branch to form a new release. All commits on `master` SHOULD **pass tests and build successfully**. Release commits SHOULD NOT contain dependencies to unreleased modules (e.g., snapshot releases).
- **`develop`** • central place for _active development_
  > All active development happens on this branch. PRs SHOULD be directed against the `develop` branch. This branch is to be considered **unstable** and may hold experimental features and/or even fail compilation during active development. During development, a module MAY depend on unreleased modules.

PRs against modules are build and checked by the pipeline, but are not published to [Artifactory].

### Versioning

Modules SHOULD be versioned according to [Semantic Versioning 2.0.0 (SemVer)](https://semver.org/). The module version is defined in the _version_ entry in `module.txt`.

Builds from `develop` are appended with `-SNAPSHOT` for snapshot builds. Note that there is only one snapshot build for a specific base version (e.g., `1.2.3-SNAPSHOT`) and subsequent snapshot builds will just override the artifact (read more about [What exactly is a Maven Snapshot and why do we need it?](https://stackoverflow.com/questions/5901378/what-exactly-is-a-maven-snapshot-and-why-do-we-need-it) on StackOverflow).
Builds from `master` will use the exact version as specific in `module.txt`. If the module was already released with that version publishing it to [Artifactory] again will fail and only the existing release will be available.

## Module Release Process

1. Make sure `develop` has the intended next version in `module.txt`
   - the version number MUST be a higher SemVer than on `master`
   - the version bump SHOULD follow SemVer (major, minor, or patch)
1. merge `develop` into `master`
   - with merge commit to be able to identify when we merged to master, i.e., which commit is a release ocmmit
   - to avoid non-linear histories we rebase on `master` before merging (this should be a no-op if `develop` is simply ahead of `master`)
   `gco master; gup; gco develop; gup; grb master; gco master; gm --no-ff develop; gp origin master;`
   - **this does the actual release!**
1. merge `master` into `develop` (or rather, reset `develop` to `master`)
   - `gco develop; git reset --hard origin master; gp origin develop` 
   - to prepare for the next release
1. increase version number on `develop` for next version
   - this allows to build pre-release `-SNAPTHOT`s from develop
   - the version number MUST be a higher SemVer than on `master`
   - this will typically be a _minor_ version

<!-- References -->

[artifactory]: http://artifactory.terasology.org
[linear-git-history]: https://www.bitsnbites.eu/a-tidy-linear-git-history/

