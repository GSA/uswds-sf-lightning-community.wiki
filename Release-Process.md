This is our official process for releasing new versions of code.

## Table of contents
1. [Principles](#principles)
1. [Versioning](#versioning)
    1. [What is a release?](#what-is-a-release)
    1. [The public API](#the-public-api)
1. [Release process](#release-process)
    1. [Publishing a new release](#publishing-a-new-release)
1. [Questions?](#questions)


## Principles
1. Follow well-established [versioning practices](#versioning)
1. Provide detailed notes for each [release](#what-is-a-release)
1. Encourage contributions and thank contributors for their hard work


## Versioning
[Semantic versioning][semver] is a method of numbering release versions that
aims to help users understand the implications of upgrading from one
[release](#what-is-a-release) to another. Semantic version numbers take the
form `major.minor.patch`, where:

* Bug fixes increment the `patch` number (e.g. `1.0.0` to `1.0.1`)
* New features increment the `minor` number and reset `patch` (e.g. `1.0.1` to
  `1.1.0`)
* Changes to the [public API](#public-api) (breaking changes) increment the
  `major` version and reset `minor` and `patch` (e.g. `1.1.2` to `2.0.0`)

### What is a release?
Technically, the release of the Lightning Community Theme core code "lives" in two
different places:

1. On GitHub as a [tag][git tag] and corresponding [release][releases]

### What gets included in a release?

* Update NPM dependencies for Prettier 
```
npm update -g
npm install
```

### The public API
In most software projects, the "public API" corresponds to a single set of
programming constructs, such as public classes or functions. For
example, any of the following should trigger a major version increment:

* Removing any Aura Attributes or Design Attributes from a Theme Layout or Component
* Upgrading to a new major version of the US Web Design System 
* Utilization of any newly released Salesforce features or functionality that are deployed three times per year. For example, the Salesforce Summer '20 release (v49) is due out in July. A new major version would be created _any_ component in this code base took advantage of the new [Override Standard Actions feature](https://releasenotes.docs.salesforce.com/en-us/summer20/release-notes/rn_networks_override_standard_actions.htm?edition=&impact=)

## Release process

### Git workflow

* We have two main branches that are never deleted:

    * `master` always points to the latest release
    * `develop` contains changes being prepped for a release

* When introducing a change (feature, bug fix, etc.):

    1. Branch off `develop`:

        ```sh
        git fetch origin
        git checkout -b feature-foo origin/develop
        ```

    1. Name your branch pretty much anything except `master`, `develop`, or
       with the `release-` or `hotfix-` prefix. Suggested prefixes include
       `refactor-`, `feature-`, `docs-`, and `patch-`.

- [ ] Remove `src/contentassets/` folder as the metadata is currently undeployable `rm -rf src/contentassets`
- [ ] Update `package.xml` to remove `contentassets` types from package

    1. File your pull request to merge into the `develop` branch.

### Publishing a new release

⚠️ In these docs, `{{ version }}` should always be replaced with the semantic version number, i.e. `1.2.1` ⚠️

#### Salesforce Package Workflow
Versioning on Salesforce Unmanaged Packages follows a `major.minor` convention and does not support `patch`. As such, the downloadable package available from Salesforce will stay current with the minor version released here in GitHub. 

- [ ] Version Name: `USWDS Lightning Community`
- [ ] Version Number: {see notes above}
- [ ] Release Notes: `https://github.com/GSA/uswds-sf-lightning-community/releases`
- [ ] Post Install Instructions: `https://github.com/GSA/uswds-sf-lightning-community`
- [ ] Description: A US Web Design System Theme for Lightning Communities. https://designsystem.digital.gov/
- [ ] Package Requirements, check both 
  - [ ] Communities or Customer Portals
  - [ ] Lightning Community Template
- [ ] Once completed, click Upload
- [ ] Copy new URL and enter into INSTALLATION.md

#### Create the release branch

- [ ] Determine if the version is a **patch** (`#.#.#`), **minor** (`#.#.0`), or **major** (`#.0.0`) version
- [ ] Branch off develop and use the branch name format `release-{{ version }}`.
```
git pull origin
git checkout -b release-{{ version }} origin/develop
```
- [ ] **If there's been further work on `develop` since branching,** merge the most recent `develop` into the version branch.


#### Merge the release into `master`

- [ ] Push the version branch up to GitHub
- [ ] Open a pull request from your release branch into `master` with the title "Release {{ version }}."
- [ ] List the key changes in the release in the pull request description. [See the v1.0.0 pull request](https://github.com/uswds/uswds/pull/1726) for an example.
- [ ] Have at least one team member approve the pull request
- [ ] Once the pull request is approved, merge it into `master`.

#### Create the release in GitHub

- [ ] In the `master` branch, zip entire directory contents to build the zip package. Name package `uswds-sf-lightning-community_v{{version}}.zip`
- [ ] In [GitHub releases](https://github.com/GSA/uswds-sf-lightning-community/releases) select `Draft a new release`
- [ ] Add the `tag`: `v{{ version }}`
- [ ] Use `target`: `master`
- [ ] Add release notes to the body
  - this should be a compilation of notes from pull requests and issues that contributed to the release. Easy way to do so is `git log {last tag}..HEAD` eg `git log v1.0.0..HEAD`
  - Sections to include
    - Description and features. Note any bugs addressed
    - Contributors
    - USWDS Version
- [ ] Have at least one team member review the release notes
- [ ] Select `Publish release`

#### Merge `master` back into `develop`
- [ ] Ensure that the `develop` branch is using the latest version `git checkout develop` `git pull`
  - Note: if squashing commits, merge `release-{{ version }` into `develop`


***

Special thanks to the US Web Design System team who's [Release Process][releaseProcess] helped guide this effort.

[releaseProcess]: https://github.com/uswds/uswds/wiki/Release-process
[semver]: http://semver.org/