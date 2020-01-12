## Table of Contents

* [High Level Release Process](#high-level-release-process)
  * [Clarity, Standardization, and Discoverability](#clarity-standardization-and-discoverability)
  * [Release Version](#release-version)
  * [Dropping and Adding Support for Python and Django Versions](#dropping-and-adding-support-for-python-and-django-versions)
  * [Oversight](#oversight)
  * [Existing Pull Requests and Issues](#existing-pull-requests-and-issues)
  * [Nice to Have](#nice-to-have)
* [Overview of How Pinax Works](#overview-of-how-pinax-works) 
  * [Pinax Package Architecture](#pinax-package-architecture) 
* [Commands](#commands) 
  * [Migrate](#migrate)  
  * [Run Unit Tests](#run-unit-tests)  
  * [Run Supported Versions Matrix](#run-supported-versions-matrix)  
* [Release Overviews](#release-overviews)
  * [Pinax 18.01 Release Overview](#pinax-1801-release-overview)
  * [Pinax 20.xx Release Overview](#pinax-20xx-release-overview)
* [General Checklists](#general-checklists)
  * [Release Planning Checklist](#release-planning-checklist)  
  * [Testing and Release Checklist](#testing-and-release-checklist)  
  * [Release Pull Request Checklist](#release-pull-request-checklist)  
  * [Documentation, Tutorials, Demos](#documentation-tutorials-demos) 
  * [Community](#community) 
* [Pinax Starter App Updates](#pinax-starter-app-updates)  
* [App Repo File Tree](#app-repo-file-tree)
  * [Old Pinax App Repo File Tree](#old-pinax-app-repo-file-tree) 
  * [New Pinax App Repo File Tree](#new-pinax-app-repo-file-tree) 
* [Community](#community)
  * [Organization-Level Default Community Health File Repo Tree](#organization-level-default-community-health-file-repo-tree) 
  * [Revised CONTRIBUTING.md](#revised-contributingmd) 
  * [New ISSUE_TEMPLATE/config.yml](#new-issue_templateconfigyml) 
  * [New ISSUE_TEMPLATE/bug_report.md](#new-issue_templatebug_reportmd) 
  * [New ISSUE_TEMPLATE/feature_request.md](#new-issue_templatefeature_requestmd) 
  * [New ISSUE_TEMPLATE/question.md](#new-issue_templatequestionmd) 
  * [New PULL_REQUEST_TEMPLATE.md](#new-pull_request_templatemd) 
  * [Automate Adding Authors to AUTHORS File](#automate-adding-authors-to-authors-file) 
* [Unit Tests](#unit-tests)
  * [Update Unit Tests](#update-unit-tests)
  * [Add Unit Tests](#add-unit-tests)
* [Supported Versions Matrix, Coverage, and Continuous Integration](#supported-versions-matrix-coverage-and-continuous-integration)
  * [Considerations for Supported Versions](#considerations-for-supported-versions)
  * [Dropping Support for Python 2](#dropping-support-for-python-2)
  * [Update Pinax Testing Tools](#update-pinax-testing-tools) 
  * [Update Makefile](#update-makefile)
  * [Update tox.ini](#update-toxini) 
  * [Update Third-Party Dependencies](#update-third-party-dependencies)
  * [Convert CircleCI to GitHub Actions Continuous Integration](#convert-circleci-to-github-actions-continuous-integration)
  * [Remove .coveragerc](#remove-coveragerc)
  * [Status Checks](#status-checks) 
* [Packaging](#packaging)
  * [Add PyPI GitHub Action to Automate Package Publishing](#add-pypi-github-action-to-automate-package-publishing)
  * [Update setup.py](#update-setuppy) 
  * [setup.py Checklist](#setuppy-checklist)
  * [Remove setup.cfg](#remove-setupcfg)
  * [Update MANIFEST.in](#update-manifestin)  
* [Additional Files](#additional-files)
  * [.gitignore Example](#gitignore-example)
  * [Update Templates](#update-templates)
* [README.md](#readmemd)
  * [README.md Checklist](#readmemd-checklist)  
  * [Standard README.md Table of Contents](#standard-readmemd-table-of-contents) 
  * [README.md Supported Versions Matrix Example](#readmemd-supported-versions-matrix-example) 
  * [Code-Fencing Examples](#code-fencing-examples) 
* [Drop Django 2.0 Support in Pinax Starter Projects](#dropping-django-20-support-in-pinax-starter-projects)
* [Looking Ahead](#looking-ahead)
  * [Replacing tox with GitHub Actions](#replacing-tox-with-github-actions) 
  * [SemVer Bots](#semver-bots) 
  * [Documentation Automation](#documentation-automation) 
  * [Security Policy](#security-policy) 
    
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

For information about dropping support for Python 2 see:
* "[Porting Python 2 Code to Python 3](https://docs.python.org/3/howto/pyporting.html)" 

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

## Overview of How Pinax Works

### Pinax Package Architecture

Pinax uses a helper class called [django-appconf](https://django-appconf.readthedocs.io) to handle Django app packaging defaults "gracefully."

## Commands

### Migrate

All apps that have models should include `makemigrations.py`. 

<!--
Instructions are needed for how to use `makemigrations.py`
-->

Run an app's migrations to create database tables:

```shell
    $ python manage.py migrate <app>
```

Run a project's migrations:

```shell
    $ python manage.py migrate
```

### Run Unit Tests

All apps should include `runtests.py`. 

Run the app's tests:

```shell
    $ python manage.py runtests.py
```

### Run Supported Versions Matrix 

All apps should include `Makefile`. 

Run the `Makefile`:

```shell
    $ Make
```

## Release Overviews

### Pinax 18.01 Release Overview

The Pinax 18.01 release was completed in the spring of 2018. Around 28 Pinax apps were included. Most updates are explained in [Converting to CircleCi and Codecov](https://github.com/pinax/pinax/wiki/Converting-to-CircleCi-and-Codecov) and [Upgrading app for Django v2.0](https://github.com/pinax/pinax/wiki/Upgrading-app-for-Django-v2.0)

Updates completed in the 18.01 release:
* Dropped support for Django 1.8, 1.9, 1.10 and Python 3.3
* Added support for Django 2.0 (See: [Upgrading app for Django v2.0](https://github.com/pinax/pinax/wiki/Upgrading-app-for-Django-v2.0))
* Converted from Travis CI to CircleCI and CodeCov (See: [Converting to CircleCi and Codecov](https://github.com/pinax/pinax/wiki/Converting-to-CircleCi-and-Codecov))
* Changed app `README.md` layouts
* Moved docs to `README.md`s
* Updated `setup.py` format
* Updated `.gitignore`

### Pinax 20.xx Release Overview

High level-updates proposed for the 20.xx release:
* Drop support for Django 2.0, Django 2.1, and Python 3.4 (Support ended in 2019)
* Drop support for Django 1.11 and Python 2.7 (Support ends in 2020)
* Support will continue for Python 3.6. 
* Support will be added for Django 2.2, and Python 3.7 and 3.8
* Support for Python 3.5 will be dropped, in order to take advantage of new features/tools available for Python 3.6; official support also ends in 2020.
* Convert CircleCI to GitHub Actions Continuous Integration
* Add PyPI GitHub Action to automate package publishing
* Create organization-level, default community health file repo and add existing and new community health files
* Add support for [Black](https://github.com/python/black), pending stable release ([Django Technical Board has adopted Black as Django's official formatter](https://twitter.com/andrewgodwin/status/1127027840296177666))

The 20.xx release will focus on apps that were included in the 18.01 release. If possible, we will included apps in the 20.xx release that were not included in the 18.01 release.

## General Checklists

### Release Planning Checklist

- [ ] Supported versions matrix updated with supported Python and Django versions
- [ ] Dependencies up-to-date, accurate, and documented (`setup.py` and `README.md`)
- [ ] `setup.py` consistent across all apps
- [ ] Consistent use of [SemVer](https://semver.org/) and `Change Log`
- [ ] Ensure that community health files in organization-level, default community health file are up-to-date

### Testing and Release Checklist

- [ ] Make the relevant updates to the app repo, based on the guidance in this file
- [ ] Make the relevant GitHub Actions and tox updates based on the guidance on this file
- [ ] Run the `Makefile` using the `Make` command to test the new supported versions matrix
- [ ] Fix the errors you see in the terminal until you see green at the end of the process
- [ ] Update `Change Log`
- [ ] Update app version number in `setup.py` (Pinax uses [SemVer](https://semver.org/))
- [ ] Create a pull request

### Release Pull Request Checklist

Before publishing
- [ ] Accurate pull request; unit test(s) included, if needed
- [ ] Updated `Change Log`
- [ ] Updated app version number in `setup.py` (Pinax uses [SemVer](https://semver.org/))

Publishing
- [ ] Tag the release
- [ ] Package should be automatically published to PyPI or test instance of PyPI by new PyPI GitHub Action anytime a tagged commit is pushed

After publishing
- [ ] App PyPI page renders properly (Note: if you need to re-publish, PyPI will not let you use the existing version number; consider publishing to the test instance of PyPI first)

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
- [ ] Ensure `AUTHORS` file is up-to-date (it's possible the process will be automated)
- [ ] Mark deprecated repos as deprecated, especially in the repo description line
- [ ] Add repo tags (Possible tags: django-project-template, python, django, pinax)

## Pinax Starter App Updates

[Pinax Starter App](https://github.com/pinax/pinax-starter-app) is a Pinax project that can be used to generate a new Pinax app. Pinax Starter App should be updated with each release to reflect the latest changes and best practices that were incorporated into the release. 

## App Repo File Tree

### Old Pinax App Repo File Tree

The following is the current Pinax app root file tree. All apps should include `Makefile` and `runtests.py`. All apps that have models should include `makemigrations.py`.

```
.circleci/config.yml
pinax/
.coveragerc
.gitignore
AUTHORS
CONTRIBUTING.md
LICENSE
Makefile
MANIFEST.in
README.md
makemigrations.py
runtests.py
setup.cfg
setup.py
tox.ini
```

### New Pinax App Repo File Tree

The following is a new, simpler Pinax app root file tree.

`.circleci/config.yml` will be replaced by `.github/workflows/test.yml`. `.coveragerc` can be removed because the content can be read from the `tox` file. `setup.cfg` will no longer be needed. `CONTRIBUTING.md` will be moved to an organization-level, default community health file repo.

```
.github/workflows/test.yml
pinax/
.gitignore
AUTHORS
LICENSE
Makefile
MANIFEST.in
README.md
makemigrations.py
runtests.py
setup.py
tox.ini
```
 
## Community 
 
### Organization-Level Default Community Health File Repo Tree
 
The following is a new organization-level, default community health file repo tree (See: https://github.com/pinax/.github).

`CONTRIBUTING.md` will be deleted from individual repos. `ISSUE_TEMPLATE.md` and `PULL_REQUEST_TEMPLATE.md` will be created for the first time.

```
.github/ISSUE_TEMPLATE/bug_report.md
.github/ISSUE_TEMPLATE/config.yml
.github/ISSUE_TEMPLATE/feature_request.md
.github/ISSUE_TEMPLATE/question.md
.github/PULL_REQUEST_TEMPLATE.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
```

### Revised CONTRIBUTING.md

New `CONTRIBUTING.md`:https://github.com/pinax/.github/blob/master/CONTRIBUTING.md

### New ISSUE_TEMPLATE/config.yml

New `config.yml`: https://github.com/pinax/.github/blob/master/.github/ISSUE_TEMPLATE/config.yml

### New ISSUE_TEMPLATE/bug_report.md

New `bug_report.md`: https://github.com/pinax/.github/blob/master/.github/ISSUE_TEMPLATE/bug_report.md

### New ISSUE_TEMPLATE/feature_request.md

New `feature_request.md`: https://github.com/pinax/.github/blob/master/.github/ISSUE_TEMPLATE/feature_request.md

### New ISSUE_TEMPLATE/question.md

New `question.md`: https://github.com/pinax/.github/blob/master/.github/ISSUE_TEMPLATE/question.md

### New PULL_REQUEST_TEMPLATE.md

New `PULL_REQUEST_TEMPLATE.md`: https://github.com/pinax/.github/blob/master/.github/PULL_REQUEST_TEMPLATE.md

### Automate Adding Authors to AUTHORS File

(See script and follow up post by @mfonism in issue "[Standardize AUTHORS Files and Automate Adding Authors](https://github.com/pinax/pinax/issues/148#issuecomment-552082355)")

## Unit Tests

### Update Unit Tests

#### Test URLs

Apps that do not include URLs need not have a test directory ```urls.py``` file or a ```ROOT_URLCONF="pinax.<app>.tests.urls",``` setting in the ```runtests.py``` file.

### Add Unit Tests

A few apps are still missing test coverage.

## Supported Versions Matrix, Coverage, and Continuous Integration

### Considerations for Supported Versions

Considerations when deciding which versions of Python to drop/add to the supported versions matrix:
* Support will be dropped for Django 2.0, Django 2.1, and Python 3.4 (Support ended in 2019)
* Support will be dropped for Django 1.11 and Python 2.7 (Support ends in early 2020)
* Support will continue for Python 3.6. 
* Support will be added for Django 2.2, and Python 3.7 and 3.8
* Support for Python 3.5 will be dropped, in order to take advantage of new features/tools available for Python 3.6; official support also ends in 2020.

New features and tools available as of Python 3.6 and up:
* Option to use Black
* Python support for type hints
* Python support for f-strings

### Dropping Support for Python 2

For information about dropping support for Python 2 see "[Porting Python 2 Code to Python 3](https://docs.python.org/3/howto/pyporting.html)." 
  
### Update Pinax Testing Tools

<!--
GitHub Actions for Continuous Integration
-->

[tox](https://tox.readthedocs.org) is used to run the test matrix. [detox](https://github.com/tox-dev/detox), a [tox](https://tox.readthedocs.org) plugin used to run tox testenvs in parallel, has been used in Pinax extensively in the past, but will be replaced with [tox parallel mode](https://tox.readthedocs.io/en/latest/example/basic.html#parallel-mode). detox is now an archived project.

[Codecov](https://codecov.io) is used to provide coverage reports. [Coverage](http://coverage.readthedocs.org) is [required to collect coverage metrics](https://github.com/codecov/example-python#how-to-generate-coverage-reports).

[Flake8](http://flake8.pycqa.org) is used to check style and complexity. Flake8 includes [Doc8](https://github.com/PyCQA/doc8) style checker, [pydocstyle](http://www.pydocstyle.org/) docstring style checker, and [McCabe](http://pypi.python.org/pypi/mccabe) complexity checker.

[Flake8 Quotes](https://github.com/zheller/flake8-quotes), a Flake8 extension for quote linting, is used to enforce double quotes. This is a Pinax design choice.

[isort](http://isort.readthedocs.io) is used to programmatically sort imports.
  
### Update Makefile

In `Makefile` and elsewhere, change references of `detox` to `tox` and `tox --parallel`. 

In the apps included in the most recent release, references to docs, documentation, and Sphinx should be gone, due to docs having been moved to `README.md`s. Docs no longer need to be generated via `Makefile`. This update might not have been made yet in deprecated apps.

### Update tox.ini

Update `tox.ini` files with current supported versions matrix info. Any reference to CircleCI needs to be removed.
 
<!--
This configuration performs testing on Python 3.5, 3.6, and 3.7 alongside Django 2.1, and 2.2. 
-->

In the example, `flake8`, `flake8-quotes`, and `isort` have been updated to most recent versions.

`isort` is required for automated import sorting and `flake8-quotes` for enforcing double quote standard.

```ini
# tox.ini

[flake8]
ignore = E265,E501,W504
max-line-length = 100
max-complexity = 10
exclude = **/*/migrations/*
inline-quotes = double

[isort]
multi_line_output=3
known_django=django
known_third_party=account,appconf,pinax
sections=FUTURE,STDLIB,DJANGO,THIRDPARTY,FIRSTPARTY,LOCALFOLDER
include_trailing_comma=True
skip_glob=**/*/migrations/*

[coverage:run]
source = pinax
omit = **/*/conf.py,**/*/tests/*,**/*/migrations/*,**/*/admin.py
branch = true
data_file = .coverage

[coverage:report]
omit = **/*/conf.py,**/*/tests/*,**/*/migrations/*,**/*/admin.py
exclude_lines =
    coverage: omit
show_missing = True

[tox]
envlist =
    checkqa,
    py35-dj{21,22}
    py36-dj{21,22}
    py37-dj{21,22}
    
[testenv]
passenv = CI CIRCLECI CIRCLE_*
deps =
    coverage
    codecov
    dj21: Django<2.2
    dj22: Django<2.3
    master: https://github.com/django/django/tarball/master

usedevelop = True
commands =
    coverage run setup.py test
    coverage report -m --skip-covered

[testenv:checkqa]
commands =
    flake8 pinax
    isort --recursive --check-only --diff pinax -sp tox.ini
deps =
    flake8 == 3.7.7
    flake8-quotes == 2.0.1
    isort == 4.3.21
```
  
### Update Third-Party Dependencies

<!--
double check example
-->

Update dependencies to their most recent version, unless otherwise noted.

Note the `[isort]` - `known_third_party` section should contain appropriate app names for every application listed in `setup.py` `install_requires` section. This snippet from `setup.py` is appropriate for the `tox.ini` above:

```python
# setup.py

setup(
    # other settings
    install_requires=[
        "django-appconf>=1.0.2",
        "django-user-accounts>=2.1.0",
    ],
)
```

### Convert CircleCI to GitHub Actions Continuous Integration

For apps that were included in the 18.01 release, the existing `.circleci/config.yml` will need to be deleted. For those that weren't, any existing `.travis.yml` will need to be deleted

All references to CircleCI throughout the repo need to be removed, for instance, in the `tox.ini` file.

A `.github/workflows/test.yml` file will need to be added to the repo.

`.github/workflows/test.yml` Example

### Remove .coveragerc

The `coverage.py` configs can be consolidated into the `tox.ini` file. The `.coveragerc` file can then be removed, because `coverage.py` can read from the `tox.ini` file (See: https://coverage.readthedocs.io/en/coverage-4.4.2/config.html). Otherwise, we have some duplicate info within `.coveragerc` and `tox.ini` files.

We would need to ensure that the `tox.ini` includes any relevant info that is only in the `.coveragerc` files, specifically, all of the omitted paths. This will primarily involve the `admin.py` path (See `.coveragerc` example below). Note: `branch = true` and `branch = 1` are both Boolean values (See: https://coverage.readthedocs.io/en/v4.5.x/config.html#syntax)

`app` refers to the name of the app

```
[run]
source = pinax
omit = pinax/app/tests/*,pinax/app/admin.py
branch = 1

[report]
omit = pinax/app/tests/*,pinax/app/admin.py
```

### Status Checks

## Packaging
  
### Add PyPI GitHub Action to Automate Package Publishing

Add the official [PyPI Publish GitHub Action](https://github.com/marketplace/actions/pypi-publish) to every Pinax app repo. 

The PyPI username and password or an API token for each app can be stored as encrypted variables in the secrets section of the repo. 

The workflow can also be setup to publish first to the test instance of PyPI, [TestPyPI](https://packaging.python.org/guides/using-testpypi/).

(After implementation, this issue can be closed: "[Auto-publish packages using CircleCI](https://github.com/pinax/pinax/issues/147)")

`.github/workflows/publish.yml` Example

### Update setup.py
 
This version of `setup.py` shows common configuration. App-specific data includes:

* `description`
* `name`
* `version`
* `url`
* `package_data` - app name without the typical `pinax-` prefix
* `install_requires`
* `tests_require`

`LONG_DESCRIPTION` contains project badges and description, in reStructured Text format, for display on PyPi.org. Replace "pinax-app" in `setup.py` with the full name of your app. Note the lines beginning with a backslash (`\`) and a space. These serve to separate badge groups and must be included exactly as is.

```python
from setuptools import find_packages, setup

VERSION = "0.0"
LONG_DESCRIPTION = """
.. image:: http://pinaxproject.com/pinax-design/patches/pinax-app.svg
    :target: https://pypi.python.org/pypi/pinax-app/

=========
Pinax App
=========

.. image:: https://img.shields.io/pypi/v/pinax-app.svg
    :target: https://pypi.python.org/pypi/pinax-app/

\ 

.. image:: https://img.shields.io/circleci/project/github/pinax/pinax-app.svg
    :target: https://circleci.com/gh/pinax/pinax-app
.. image:: https://img.shields.io/codecov/c/github/pinax/pinax-app.svg
    :target: https://codecov.io/gh/pinax/pinax-app
.. image:: https://img.shields.io/github/contributors/pinax/pinax-app.svg
    :target: https://github.com/pinax/pinax-app/graphs/contributors
.. image:: https://img.shields.io/github/issues-pr/pinax/pinax-app.svg
    :target: https://github.com/pinax/pinax-app/pulls
.. image:: https://img.shields.io/github/issues-pr-closed/pinax/pinax-app.svg
    :target: https://github.com/pinax/pinax-app/pulls?q=is%3Apr+is%3Aclosed

\ 

.. image:: http://slack.pinaxproject.com/badge.svg
    :target: http://slack.pinaxproject.com/
.. image:: https://img.shields.io/badge/license-MIT-blue.svg
    :target: https://opensource.org/licenses/MIT/

\ 

``pinax-app`` is a useful app for the Django web framework.
 
``pinax-app`` does this and that.

Supported Django and Python Versions
------------------------------------

+-----------------+-----+-----+-----+
| Django / Python | 3.5 | 3.6 | 3.7 |
+=================+=====+=====+=====+
|  2.1            |  *  |  *  |  *  |
+-----------------+-----+-----+-----+
|  2.2            |  *  |  *  |  *  |
+-----------------+-----+-----+-----+
"""

setup(
    author="Pinax Team",
    author_email="team@pinaxproject.com",
    description="<project description> for the Django web framework",
    name="pinax-app",
    long_description=LONG_DESCRIPTION,
    version=VERSION,
    url="http://github.com/pinax/pinax-app/",
    license="MIT",
    packages=find_packages(),
    package_data={
        "app_name": []
    },
    install_requires=[
        "django>=2.1",
    ],
    tests_require=[
    ],
    test_suite="runtests.runtests",
    classifiers=[
        "Development Status :: 5 - Production/Stable",
        "Environment :: Web Environment",
        "Framework :: Django",
        "Framework :: Django :: 2.1",
        "Framework :: Django :: 2.2",
        "Intended Audience :: Developers",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
        "Programming Language :: Python",
        "Programming Language :: Python :: 3.5",
        "Programming Language :: Python :: 3.6",
        "Programming Language :: Python :: 3.7",
        "Topic :: Software Development :: Libraries :: Python Modules",
    ],
    zip_safe=False
)
```

### setup.py Checklist

- [ ] Badges in correct order (including any new/missing one(s)), and rendering properly
- [ ] Correct `setup.py` variables
- [ ] Updated supported versions matrix (Also in `README.md`)
- [ ] Improved features descriptions, if possible (Also in `README.md`)
- [ ] Updated Pinax team email in `setup.py` (team@pinaxproject.com not team@pinaxprojects.com) (See: https://github.com/pinax/pinax/issues/139)
- [ ] If needed, updated classifiers `install_requires` and `tests_require`
- [ ] Updated classifiers

### Remove setup.cfg

When Python 2 support dropped, apparently the universal wheel syntax can be removed from the `setup.cfg` and a pure Python wheel used instead (See the [PyPi Sample Project](https://github.com/pypa/sampleproject/blob/master/setup.cfg) or [Packaging Tutorial Wheels](https://packaging.python.org/guides/distributing-packages-using-setuptools/#wheels) section for more info). That is, if a `setup.cfg` is needed at all.

With universal wheel syntax:

```python
[bdist_wheel]
universal=1
```

Without universal wheel syntax:

```python
[bdist_wheel]
```

### Update MANIFEST.in

The `MANIFEST.in` should include:

```python
include AUTHORS
include LICENSE
include README.md
```

The `MANIFEST.in` could include any of the following lines, depending upon if that folder is included in the app:

```python
recursive-include pinax/<app>/static *
recursive-include pinax/<app>/locale *
recursive-include pinax/<app>/templates *
```

## Additional Files

### .gitignore Example

Apps included in the last release should already have an up-to-date `.gitignore`. Before updating a `.gitignore`, take a moment to check that you are not removing anything important in the process. 

(Possible addition: VSCode/PyCharm)

Note: pinax-images `.gitignore` includes additional info

```
MANIFEST
.DS_Store

# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]

# Distribution / packaging
.Python
env/
build/
develop-eggs/
dist/
docs/_build/
eggs/
lib/
lib64/
parts/
sdist/
var/
*.egg-info/
.installed.cfg
*.egg
*.eggs
.python-version

# Pipfile
Pipfile
Pipfile.lock

# Installer logs
pip-log.txt
pip-delete-this-directory.txt

# Unit test / coverage reports
htmlcov/
.tox/
.coverage
.cache
nosetests.xml
coverage.xml

# IDEs
.idea/
```

### Update Templates

Some apps should have templates and are missing them. Some templates that should be in pinax-templates are still in individual apps. Add or move templates when possible.

If templates are added to pinax-templates, add the standard pinax-templates blurb to the `README.md` of the app the templates belong to.

## README.md

### README.md Checklist

- [ ] `README.md` organized into standard Pinax `README.md` layout (See: [pinax-announcements README](https://github.com/pinax/pinax-announcements/blob/master/README.md))
- [ ] Verify app name is correct throughout `README.md` (usually pinax-<app>)
- [ ] Table of contents, in correct order, with no deadlinks
- [ ] Patch, if it exists; if not, make one (Patrick has created these in the past)
- [ ] Badges in correct order (including any new/missing one(s)), and rendering properly
- [ ] Standard `About Pinax`, `Contribute`, `Code of Conduct`, `Connect with Pinax`, and `License` sections
- [ ] Improved features descriptions, if possible (Also in `setup.py`)
- [ ] Updated supported versions matrix (Also in `setup.py`; See: supported versions matrix example)
- [ ] Updated dependencies information
- [ ] Accurate installation instructions
- [ ] Docs moved to `README.md` (For apps included in the latest release, `README.rst` files should have already been converted into `README.md` files, with the `MANIFEST.in` reflecting the new file name ending.)
- [ ] Improved usage docs
- [ ] If templates have been added or moved to pinax-templates, a standard pinax-templates blurb should have been added to `README.md` of the app the templates belong to
- [ ] Accurate `Change Log`
- [ ] If applicable, `History` section that provides special project/app history
- [ ] Accurate code-fencing across `README.md`s (See: code-fencing example; spacing varies among `README.md`s)
- [ ] Lack of typos

Note: I am considering adding a dedicated `App Demo` section. A link in the `README.md` would lead to the exemplary demo the app is included in.

### Standard README.md Table of Contents

Table of Contents
* About Pinax
* Overview
  * Features
  * Dependencies (if applicable)
  * Supported Django and Python Versions
* Documentation
  * Installation
  * Usage
  * Templates (if applicable)
* Change Log
* History (if applicable)
* Contribute
* Code of Conduct
* Connect with Pinax
* License

### README.md Supported Versions Matrix Example

### Code-Fencing Examples

Code-fence all code examples with these common language names: `shell`, `python`, and `django` in order to get syntax highlighting. Use `django` for templates, Github will syntax highlight correctly.

#### `shell`

> \`\`\`shell  
> $ pip install pinax-eventlog  
> \`\`\`  

produces

```shell
$ pip install pinax-eventlog
```

#### `python`

> \`\`\`python  
> 
>     # myapp/apps.py  
>   
>     from django.apps import AppConfig  
>     from django.db.models.signals import post_migrate  
>   
>     from myapp.signals import handlers  
>   
>     class MyAppConfig(AppConfig):  
>         name = 'myapp'  
>         verbose_name = 'My App'  
>   
>         def ready(self):  
>             post_migrate.connect(handlers.create_notice_types, sender=self)  
> \`\`\`  

produces

```python
# myapp/apps.py

from django.apps import AppConfig
from django.db.models.signals import post_migrate

from myapp.signals import handlers

class MyAppConfig(AppConfig):
    name = 'myapp'
    verbose_name = 'My App'

    def ready(self):
        post_migrate.connect(handlers.create_notice_types, sender=self)
```

#### `django`

> \`\`\`django  
> 
>     {% testimonials as quotes %}  
>     {% for quote in quotes %}  
>     <p class="lead">  
>         {{quote.text}}  
>         {{quote.author}}  
>     </p>  
>     {% endfor %}  
> 
> \`\`\`

produces
  
```django
{% testimonials as quotes %}
{% for quote in quotes %}
<p class="lead">
    {{quote.text}}
    {{quote.author}}
</p>
{% endfor %}
```

## Dropping Django 2.0 Support in Pinax Starter Projects

By dropping Django 2.0, we will be able to remove from the Pinax Starter Projects if/else statements that complicate the code.

```django
from django.conf import settings
from django.contrib import admin
{% if django_version < "2" %}from django.conf.urls import include, url{% endif %}
from django.conf.urls.static import static
{% if django_version >= "2" %}from django.urls import include, path{% endif %}
from django.views.generic import TemplateView


urlpatterns = [{% if django_version >= "2" %}
    path("", TemplateView.as_view(template_name="homepage.html"), name="home"),
    path("admin/", admin.site.urls),
    path("account/", include("account.urls")),
{% else %}
    url(r"^$", TemplateView.as_view(template_name="homepage.html"), name="home"),
    url(r"^admin/", admin.site.urls),
    url(r"^account/", include("account.urls")),
{% endif %}]

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

## Looking Ahead

### Replacing tox with GitHub Actions

We are replacing CircleCI with GitHub Actions CI.

While it's tempting to go one step further and use GitHub Actions in place of tox as well, Pinax already has a well-established local testing process handled by tox and a `Makefile`. 

Perhaps it's best to leave tox in place and re-evaluate in the future as GitHub Actions tools and examples mature.

### SemVer Bots

Several [Probot](https://probot.github.io/) apps based on the Semantic Versioning specification can be used together to automate the release process. Unfortunately, this suite of apps was written specifically for node.js, but the possibility of creating a Python version has been brought up in a [Probot issue](https://github.com/semantic-release/git/issues/172#issuecomment-557203217).

Several Probot apps of interest:
* [Semantic Pull Requests](https://probot.github.io/apps/semantic-pull-requests/)
* [Semantic Release](https://github.com/semantic-release/semantic-release)
* [Release Drafter](https://probot.github.io/apps/release-drafter/)

### Documentation Automation

(See also issue: "[Automatic site building and deployments with mkdocs](https://github.com/pinax/pinax/issues/137)")

### Security Policy

Pinax does not have a dedicated security plan.

Although it's rare to have a Pinax security issue brought up, it's an important aspect of maintenance. 

A security policy can be added to an organizational-level, default community health files repo as a file named `SECURITY.md`. 

Although more detailed than what would be needed for Pinax, check out [Django's security policy](https://docs.djangoproject.com/en/dev/internals/security/) for an example of a thorough, large-scale policy.

(For more info, see: "[Adding a security policy to your repo](https://help.github.com/en/github/managing-security-vulnerabilities/adding-a-security-policy-to-your-repository)")
