# Release

Table of Contents

* [High Level Release Process](#high-level-release-process)
  * [What is a Pinax Release?](#what-is-a-pinax-release?) 
  * [Dropping and Adding Support for Python and Django Versions](#dropping-and-adding-support-for-python-and-django-versions)
  * [Nice to Have Improvements](#nice-to-have-improvements)   
* [Release Management](#release-management)  
  * [Oversight](#oversight)  
  * [Release Versioning](#release-versioning)
  * [App Versioning](#app-versioning)
  * [Existing Pull Requests and Issues](#existing-pull-requests-and-issues)  
* [General Checklists](#general-checklists)
  * [Release Planning Checklist](#release-planning-checklist)  
  * [Testing and Release Checklist](#testing-and-release-checklist)  
  * [Release Pull Request Checklist](#release-pull-request-checklist)  
  * [Documentation, Tutorials, Demos](#documentation-tutorials-demos) 
  * [Community](#community) 

## High Level Release Process

### What is a Pinax Release?

### Dropping and Adding Support for Python and Django Versions

Generally, Pinax supports the officially supported versions of Python and Django. 

For more information, see the following Django docs:
* [Django supported versions chart](https://www.djangoproject.com/download/)
* [Django supported versions policy](https://docs.djangoproject.com/en/dev/internals/release-process/#supported-versions)
* "[Upgrading Django to a newer version](https://docs.djangoproject.com/en/dev/howto/upgrade-version/)"
* "[What Python version should I use with Django?](https://docs.djangoproject.com/en/dev/faq/install/#what-python-version-should-i-use-with-django)" 
* Django release notes "Python Compatibility" section (Example: Release 3.0 "[Python Compatibility](https://docs.djangoproject.com/en/dev/releases/3.0/#python-compatibility)")

### Nice to Have Improvements

* Automation improvements
* Increased [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)-ness.
* CI improvements
* Packaging improvements

## Release Management

### Oversight

* Update wiki with current and historical release info (See: https://github.com/pinax/pinax/wiki)
* Use a spreadsheet to track updates to individual apps
* Use GitHub milestones within repos, as needed

### Release Versioning

* Pinax releases follow the [CalVer (Calendar Versioning)](https://calver.org/) specification.
* Use `yy.mm` for a limited timeframe
* Otherwise, use `yy.xx`

### App Versioning

* Pinax individual app releases follow the [SemVer (Semantic Versioning)](https://semver.org/) specification.

### Existing Pull Requests and Issues

Anytime possible:

* Triage, merge, and close PRs
* Triage and close issues

## General Checklists

### Release Planning Checklist

- [ ] Supported versions matrix updated with supported Python and Django versions
- [ ] Dependencies up-to-date, accurate, and documented (`setup.py` and `README.md`)
- [ ] `setup.py` consistent across all apps
- [ ] Consistent use of [SemVer](https://semver.org/) and `Change Log`
- [ ] Ensure that community health files in organization-level, default community health file are up-to-date

### Testing and Release Checklist

- [ ] Make the relevant updates to the app repo, based on the guidance in release plan
- [ ] Make the relevant GitHub Actions and tox updates based on the guidance on the release plan
- [ ] Run the `Makefile` using the `Make` command to test the new supported versions matrix
- [ ] Fix the errors you see in the terminal until you see green at the end of the process
- [ ] Update `Change Log`
- [ ] Update app version number in `setup.py` (Pinax uses [SemVer](https://semver.org/))
- [ ] Create a pull request

### Release Pull Request Checklist

Before publishing
- [ ] Accurate pull request; unit test(s) included, if needed
- [ ] Updated app version number in `setup.py` (Pinax uses [SemVer](https://semver.org/))
- [ ] Updated `Change Log`, using new app version number

Publishing
- [ ] Ensure `AUTHORS` file is up-to-date (it's possible the process will be automated)
- [ ] Tag the release
- [ ] Package should be automatically published to PyPI or test instance of PyPI by new PyPI GitHub Action anytime a tagged commit is pushed

After publishing
- [ ] App PyPI page renders properly (Note: if you need to re-publish, PyPI will not let you use the existing version number; consider publishing to the test instance of PyPI first)

<!--
### Possibly Deprecated Checklist

Script https://github.com/pinax/pinax/blob/master/check.py can help identify which apps need releases. Be sure to install requirements as specified.

* do a release on GitHub with tag of form `v1.2.3` and release name of `1.2.3`, using the changelog entry for the release notes
* do `git clean -fdx`
* publish to pypi with `python setup.py sdist bdist_wheel upload`

see also https://github.com/pinax/pinax/issues/113
-->

### Documentation, Tutorials, Demos

Must Have
- [ ] Accurate installation instructions (Apps included in the most recent release should all have basic installation instructions)

Nice to Have
- [ ] Improved usage docs
- [ ] New tutorials
- [ ] New or improved Pinax Starter Project
- [ ] New or improved demo that showcases a Pinax Starter Project or app

### Community

- [ ] Ensure repo has a correct, up-to-date `LICENSE`, if needed (Most Pinax repos include an MIT License; some dates could be incorrect at this time, especially for deprecated or non-app repos)
- [ ] Mark deprecated repos as deprecated, especially in the repo description line
- [ ] Add repo tags (Possible tags: django-project-template, python, django, pinax)