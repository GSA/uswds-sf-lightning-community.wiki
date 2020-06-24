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
Technically, the release of the Web Design System core code "lives" in two
different places:

1. On GitHub as a [tag][git tag] and corresponding [release][releases]


### The public API
In most software projects, the "public API" corresponds to a single set of
programming constructs, such as public classes or functions. For
example, any of the following should trigger a major version increment:

* Removing any Aura Attributes or Design Attributes from a Theme Layout or Component
* Upgrading to a new major version of the US Web Design System 
* Utilization of any newly released Salesforce features or functionality that are deployed three times per year. For example, the Salesforce Summer '20 release (v49) is due out in July. A new major version would be created _any_ component in this code base took advantage of the new [Override Standard Actions feature](https://releasenotes.docs.salesforce.com/en-us/summer20/release-notes/rn_networks_override_standard_actions.htm?edition=&impact=)

## Release process

### Salesforce Package Workflow
Versioning on Salesforce Unmanaged Packages follows a `major.minor` convention and does not support `patch`. As such, the version number listed in Salesforce should match the `major.minor` number in Github. If a `patch` has been applied, leave the version number as is.

- [ ] Version Name: `USWDS Lightning Community`
- [ ] Version Number: {see notes above}
- [ ] Release Notes: `https://github.com/GSA/uswds-sf-lightning-community/releases`
- [ ] Post Install Instructions: https://github.com/GSA/uswds-sf-lightning-community
- [ ] Description: A US Web Design System Theme for Lightning Communities. https://designsystem.digital.gov/
- [ ] Package Requirements, check both 
  - [ ] Communities or Customer Portals
  - [ ] Lightning Community Template
- [ ] Once completed, click Upload
- [ ] Copy new URL and enter into INSTALLATION.md

### Git workflow


Special thanks to the US Web Design System team who's [Release Process][releaseProcess] helped guide this effort.

[releaseProcess]: https://github.com/uswds/uswds/wiki/Release-process
[semver]: http://semver.org/