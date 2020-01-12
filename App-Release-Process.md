# Release

## Table of Contents

* [High Level Release Process](#high-level-release-process)
  * [Clarity, Standardization, and Discoverability](#clarity-standardization-and-discoverability)
  * [Release Version](#release-version)
  * [Dropping and Adding Support for Python and Django Versions](#dropping-and-adding-support-for-python-and-django-versions)
  * [Oversight](#oversight)
  * [Existing Pull Requests and Issues](#existing-pull-requests-and-issues)
  * [Nice to Have](#nice-to-have)
  * [Checklist](#checklist)

## High Level Release Process

### Clarity, Standardization, and Discoverability

We strive for clarity, standardization, and discoverability anytime possible. This makes it easier to maintain Pinax, and easier to onboard newcomers. Ideally, Pinax maintainers should become involved as late in the process as possible.

### Release Version

* Version follows the convention `yy.mm` for limited timeframe
* Otherwise `yy.xx`

### Dropping and Adding Support for Python and Django Versions

Generally, Pinax supports the officially supported versions of Python and Django. 

For more information, see the following Django docs:
* [Django supported versions chart](https://www.djangoproject.com/download/)
* [Django supported versions policy](https://docs.djangoproject.com/en/dev/internals/release-process/#supported-versions)
* "[Upgrading Django to a newer version](https://docs.djangoproject.com/en/dev/howto/upgrade-version/)"
* "[What Python version should I use with Django?](https://docs.djangoproject.com/en/dev/faq/install/#what-python-version-should-i-use-with-django)" 
* Django release notes "Python Compatibility" section (Example: Release 3.0 "[Python Compatibility](https://docs.djangoproject.com/en/dev/releases/3.0/#python-compatibility)")

### Oversight

* Update wiki with current and historical release info (See: https://github.com/pinax/pinax/wiki)
* Use a spreadsheet to track updates to individual apps
* Use GitHub milestones within repos, as needed

### Existing Pull Requests and Issues

Anytime possible:

* Triage PRs
* Merge PRs
* Close issues

### Nice to Have

* Automation improvements
* CI improvements
* Packaging improvements

### Checklist

Script https://github.com/pinax/pinax/blob/master/check.py can help identify which apps need releases. Be sure to install requirements as specified.

* make sure all issues are triaged
* make sure all pull-requests are triaged
* establish new version number based on semver
* update docs/changelog.md
* make sure AUTHORS is up-to-date for new contributions
* update setup.py
* confirm CI passed (CircleCi or Travis)
* do a release on GitHub with tag of form `v1.2.3` and release name of `1.2.3`, using the changelog entry for the release notes
* do `git clean -fdx`
* publish to pypi with `python setup.py sdist bdist_wheel upload`

see also https://github.com/pinax/pinax/issues/113