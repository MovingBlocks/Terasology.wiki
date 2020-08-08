This is a guide for maintainers to explain how the [CI/CD pipeline](http://jenkins.terasology.io/teraorg/job/Terasology/job/Modules/) for modules in the [Terasology :octocat: ](https://github.com/Tearsology) organization works, and what steps should be taken to release a new version of a module. 

## CI/CD Setup

Modules in the [Terasology :octocat: ](https://github.com/Tearsology) organization follow a **two-branch setup** with `master` and `develop`. Commits to these branches are automatically built and published to our [Artifactory], either as a release or as snapshots.

### Branches

- **`master`** • the _release_ branch 
  > In the current state, modules only evolve forward and are not tied to a support or maintenance window. There is only a single track for releases (e.g., no bug fixes or patches on older releases). The release branch is infrequently updated with the latest state from the develop branch to form a new release. All commits on `master` SHOULD **pass tests and build successfully**. Release commits SHOULD NOT contain dependencies to unreleased modules (e.g., snapshot releases).
- **`develop`** • central place for _active development_
  > All active development happens on this branch. PRs SHOULD be directed against the `develop` branch. This branch is to be considered **unstable** and may hold experimental features and/or even fail compilation during active development. During development, a module MAY depend on unreleased modules.

PRs against modules are built and checked by the pipeline, but not published to [Artifactory].

### Versioning

Modules SHOULD be versioned according to [Semantic Versioning 2.0.0 (SemVer)](https://semver.org/). The module version is defined in the _version_ entry in `module.txt`.

Builds from `develop` are appended with `-SNAPSHOT` for snapshot builds. Note, that there is only one snapshot build for a specific base version (e.g., `1.2.3-SNAPSHOT`) and subsequent snapshot builds will just override the artifact (read more about [What exactly is a Maven Snapshot and why do we need it?](https://stackoverflow.com/questions/5901378/what-exactly-is-a-maven-snapshot-and-why-do-we-need-it) on StackOverflow).
Builds from `master` will use the exact version as specified in `module.txt`. If the module was already released with that version, publishing it to [Artifactory] again will fail and only the existing release will be available.

## Module Release Process

Releasing a module involves a couple of manual steps to merge changes into the _release branch_ and prepare the development branch for further contributions.

1. **Decide on release version** • Make sure `develop` has the intended next version in `module.txt`

    _The version number MUST be a higher SemVer than the current version of `master`. The version bump SHOULD follow SemVer specifications, e.g., increase the major version for breaking changes, or do a patch release if only internal behavior was fixed. You can [compare commits or branches](https://docs.github.com/en/github/committing-changes-to-your-project/comparing-commits) on Github easily like this:_
    ```
    https://github.com/Terasology/{{module}}/compare/master...develop
    ```
    _If the version needs to be changed, just update it in `module.txt` and commit the change with the following message:_

    > `release: version {{version}}`

1. **Merge `develop` into `master`** • This triggers the actual release!

    _The merge SHOULD happen with a **merge commit** to be able to identify when we merged to master, i.e., which commit is a release commit. To avoid [non-linear history][linear-git-history] we rebase `develop` on `master` before merging (this should be a no-op if `develop` is simply ahead of `master`). The final commit is done with `--no-ff` to prevent fast-forward merges and create a merge commit:_
    
    ```sh
    git checkout master
    git pull
    git checkout develop
    git pull
    git rebase master
    git checkout master
    git merge --no-ff develop
    git push origin master
    ```

    Until we have automatic tagging or a tag-based release process it is recommended to manually [create and push an annotated tag][git-tag] for the respective version on `master`. For a module release v1.2.3 the tag process is:

    ```sh
    git tag -a v1.2.3 -m "Release version 1.2.3"
    git push --tags
    ```
1. **Prepare for next release** • Reset `develop` and bump version

    > 🚧 Is resetting `develop` really necessary ❓

    _After creating a merge commit to merge the develop branch into the release branch now reset `develop` to the latest state of `master` - both branches are even and we can start fresh with the next development goals. To reset the development branch, run the following command that pushes the state of `master` to `develop`._

    ```sh
    git push origin master:develop
    ``` 
    _Finally, we have to increase the version number on `develop` to be able to get pre-release `-SNAPSHOT` builds for any progress on the development branch. Therefore, the version number MUST be a higher SemVer than the version just released on `master`. This will typically be a **minor** version bump. To do this, just update the version in `module.txt` and commit the change with the following message:_

    > `chore: prepare snapshot builds for {{version}}`

## Publish an Artifact Manually

The builds steps for modules are defined in the [Jenkinsfile](https://github.com/MovingBlocks/ModuleJteConfig/blob/master/Jenkinsfile) of the [ModuleJteConfig repository](https://github.com/MovingBlocks/ModuleJteConfig).

> 🚧 TODO: describe manual steps to build and publish an artifact manually, i.e., what steps does Jenkins do?

<!-- References -->

[artifactory]: http://artifactory.terasology.org
[git-tag]: https://www.atlassian.com/git/tutorials/inspecting-a-repository/git-tag
[linear-git-history]: https://www.bitsnbites.eu/a-tidy-linear-git-history/
