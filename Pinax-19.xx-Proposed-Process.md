# Table of Contents

* [Pinax 18.01 Release Overview](#pinax-1801-release-overview)
* [Pinax 19.xx Release Overview](#pinax-19xx-release-overview)
* [A Few Important Notes About the Release Process](#a-few-important-notes-about-the-release-process)
  * [Standardization and Consistency](#standardization-and-consistency)
  * [Version](#version)
  * [Oversight](#oversight)
  * [Triaging](#triaging)
  * [Pinax Starter App](#pinax-starter-app)
  * [Nice to Have](#nice-to-have)
* [High Level Release Instructions](#high-level-release-instructions)
  * [If You Are Submitting a Release PR](#if-you-are-submitting-a-release-pr)
  * [If You Are Accepting a Release PR](#if-you-are-accepting-a-pr)
* [Possible Innovations](#possible-innovations)
  * [Packaging Automation](#packaging-automation)
  * [GitHub Actions CI](#github-actions-ci)
  * [Documentation Automation](#documentation-automation)
  * [Bots](#bots)
* [Packaging](#packaging)
  * [Possible Packaging Improvements](#possible-packaging-improvements)
  * [Things to Watch For](#things-to-watch-for)
  * [Update setup.cfg](#update-setupcfg)
  * [Update setup.py](#update-setuppy)
  * [Update MANIFEST.in](#update-manifestin)
* [Continuous Integration, Coverage, and Test Matrix](#continuous-integration-coverage-and-test-matrix)
  * [Option 1- Implement GitHub Actions CI](#option-1-implement-github-actions-ci)
  * [Option 2- Update CircleCI Configuration](#option-2-update-circleci-configuration)
  * [Convert tox.ini](#convert-toxini)
  * [Add CodeCov Support](#add-codecov-support)
* [App Repo Files](#app-repo-files)
  * [Files to Include in App Repos](#files-to-include-in-app-repos)
  * [makemigrations.py](#makemigrationspy)
  * [Update .gitignore](#update-gitignore)
  * [Update .coveragerc](#update-coveragerc)
  * [Update Makefile](#update-makefile)
* [Unit Tests](#unit-tests)
  * [Add Tests](#add-tests)
  * [Run Tests](#run-tests)
* [Templates](#templates)
* [README.md](#readmemd)
  * [Converting Docs from README.rst to README.md](#converting-docs-from-readmerst-to-readmemd)
  * [README.md Accuracy and Updates](#readmemd-accuracy-and-updates)
* [Community](#community)
  * [License](#license)
  * [Contributing](#contributing)
  * [Authors](#authors)
  * [Deprecation](#deprecation)
  * [Tags](#tags)
* [Documentation, Pinax Starter Projects, and Demos](#documentation-pinax-starter-projects-and-demos)
  * [Improve Documentation](#improve-documentation)
  * [Improving Pinax Starter Projects and Demos](#improve-pinax-starter-projects-and-demos)
* [Drop Django 2.0 Support in Pinax Starter Projects](#dropping-django-20-support-in-pinax-starter-projects)
* [Special Instructions for Apps Not Included in 18.01](#special-instructions-for-apps-not-included-in-1801)

## Pinax 18.01 Release Overview

The Pinax 18.01 release was completed in the spring of 2018. Around 28 Pinax apps were included. Most updates are explained in [Converting to CircleCi and Codecov](https://github.com/pinax/pinax/wiki/Converting-to-CircleCi-and-Codecov) and [Upgrading app for Django v2.0](https://github.com/pinax/pinax/wiki/Upgrading-app-for-Django-v2.0)

Updates completed in the 18.01 release:
* Dropped support for Django 1.8, 1.9, 1.10 and Python 3.3
* Added support for Django 2.0 (See: [Upgrading app for Django v2.0](https://github.com/pinax/pinax/wiki/Upgrading-app-for-Django-v2.0))
* Converted from Travis CI to CircleCI and CodeCov (See: [Converting to CircleCi and Codecov](https://github.com/pinax/pinax/wiki/Converting-to-CircleCi-and-Codecov))
* Changed app README.md layouts
* Moved docs to README.mds
* Updated setup.py format
* Updated .gitignore (possible additions: VSCode/PyCharm)

## Pinax 19.xx Release Overview

High level-updates proposed for the 19.xx release:
* Drop support for Django 1.11 and Python 2.7 [(Official support ends in 2020)](https://docs.djangoproject.com/en/dev/faq/install/#what-python-version-should-i-use-with-django)
* Drop support for Django 2.0 and Python 3.4 (Django 2.0 end-of-life was April 2019, Python 3.4 end-of-life was March 2019: https://docs.djangoproject.com/en/2.2/releases/2.0/#python-compatibility)
* Add support for Django 2.1, 2.2 and Python 3.7
* Add support for [Black](https://github.com/python/black) pending stable release [(Django Technical Board has adopted Black as Django's official formatter)](https://twitter.com/andrewgodwin/status/1127027840296177666)
* Improve README.mds and community docs (possibly including auto-deploy)
* Add auto-package publish using CircleCI (Michael has offered to assist with this)

The 19.xx release will focus on apps that were included in the 18.01 release. If possible, we will included apps in the 19.xx release that were not included in the 18.01 release.

See also: https://github.com/pinax/pinax/issues/146

## A Few Important Notes About the Release Process

### Standardization and Consistency

We strive for standardization and consistency anytime possible. This makes it easier to maintain Pinax, and easier for newcomers to understand individual projects and apps and the ecosystem as a whole.

### Version

* Version follows the convention yy.mm for limited timeframe
* Otherwise yy.xx

### Oversight

* We use a wiki to store current and historical release info: https://github.com/pinax/pinax/wiki
* We use a spreadsheet to track updates to individual apps
* At times, GitHub milestones have been used within repos

### Triaging

Anytime possible:

* Triage PRs
* Merge PRs
* Close issues

### Pinax Starter App

[Pinax Starter App](https://github.com/pinax/pinax-starter-app) should be updated to reflect the latest best practices included in the new release (See: https://github.com/pinax/pinax-starter-app/issues/24). Pinax Starter App can be used to generate a new Pinax app.

### Nice to Have

* Automation improvements
* CI improvements
* Packaging improvements

## High Level Release Instructions

### If You Are Submitting a Release PR

* Make the relevant updates to the app repo based on the info in this file
* After making the CircleCI and tox updates in particular, run Makefile by using the command ```Make``` or run ```tox --parallel``` directly to test the new matrix; fix the errors you see in the terminal until you see green at the end of the process
* Update the changelog and app version number in setup.py (see [SemVer](https://semver.org/) for more info about how version number works)
* Create a PR

### If You Are Accepting a Release PR

* Before merging PR, check that all of the necessary updates have been made, including update to changelog and app version number
* Tag the release and publish to PyPi (see the official publishing/PyPi docs and GitHub docs for more info about packaging, releases, and publishing to PyPi)
* After publishing to PyPi, check that the app PyPi page renders properly (Note: if you need to re-publish, PyPi will not let you use the existing version number)

## Possible Innovations

The following are a few innovations that could be used to make the Pinax workload more manageable.

### Packaging Automation

Pinax packages could be auto-published using a GitHub Action. See [Semantic Release](https://github.com/semantic-release/semantic-release) (node.js) as an example.

### GitHub Actions CI

CircleCI could be replaced with a simpler, native GitHub Actions CI workflow. 

See the Continuous Integration, Coverage, and Test Matrix section for more information.

### Documentation Automation

### Bots

Bots could be used to automate some repetitive tasks in the Pinax GitHub organization. See [Probot Apps](https://probot.github.io/apps/) or [GitHub Actions Marketplace](https://github.com/marketplace?type=actions) for examples.

## Packaging

### Possible Packaging Improvements

We need to review our packaging process and incorporate any applicable new best practices

* Consider using [Twine](https://github.com/pypa/twine), including updating docs (See: https://github.com/pinax/pinax/issues/144)
* Consider adding `check-manifest` and `python setup.py` check tox.ini (See: https://github.com/pypa/sampleproject/blob/master/tox.ini)
* Add auto-package publish using CircleCI (not sure how credentials would be dealt with; See .gitignore)

### Things to Watch For

* Update Pinax team email in setup.py (team@pinaxproject.com not team@pinaxprojects.com) (See: https://github.com/pinax/pinax/issues/139)
* Make setup.py content order consistent across all apps
* Make sure we are consistent with SemVer

### Update setup.cfg

If we drop Python 2 support, apparently we can remove the universal wheel syntax from the set.cfg and use a pure Python wheel instead (See the [PyPi Sample Project](https://github.com/pypa/sampleproject/blob/master/setup.cfg) or [Packaging Tutorial Wheels](https://packaging.python.org/guides/distributing-packages-using-setuptools/#wheels) section for more info). That is, if a set.cfg is needed at all.

With universal wheel syntax:

```python
[bdist_wheel]
universal=1
```

Without universal wheel syntax:

```python
[bdist_wheel]
```

### Update setup.py

This version of `setup.py` shows common configuration. App-specific data includes:

* `description`
* `name`
* `version`
* `url`
* `package_data` - app name without the typical `pinax-` prefix
* `install_requires`
* `tests_require`

`LONG_DESCRIPTION` contains project badges and description, in reStructured Text format, for display on PyPi.org. Replace "pinax-app" in setup.py with the full name of your app. Note the lines beginning with a backslash (`\`) and a space. These serve to separate badge groups and must be included exactly as is.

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

### MANIFEST.in

The MANIFEST.in should include:

```python
include AUTHORS
include LICENSE
include README.md
```

The MANIFEST.in could include any of the following lines, depending upon if that folder is included in the app:

```python
recursive-include pinax/<app>/static *
recursive-include pinax/<app>/locale *
recursive-include pinax/<app>/templates *
```

## Continuous Integration, Coverage, and Test Matrix

### Option 1- Implement GitHub Actions CI

In August, GitHub announced that [GitHub Actions now supports continuous integration](https://github.blog/2019-08-08-github-actions-now-supports-ci-cd/). As of November 13, GitHub Actions has entered general availability. Here is the documentation for "[Setting up continuous integration using GitHub Actions](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/setting-up-continuous-integration-using-github-actions)" and the documentation for "[Caching dependencies to speed up workflows](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/caching-dependencies-to-speed-up-workflows)." Using GitHub Actions for CI would render CircleCI unnecessary for Pinax.

Here is a Python/Django [GitHub Actions Matrix Demo](https://github.com/jefftriplett/python-github-actions-matrix-demo).

If GitHub Actions CI is used instead of CircleCI, all references to CircleCI throughout the repo would need to be removed, for instance, in the `tox.ini` file.

### Option 2- Update CircleCi Configuration

Update `.circleci/config.yml` files with current test matrix info

Note the additional `- v2-deps` is not a typo. It's for caching and should be added to all app `config.yml` files. Also, all apps should show the same Docker image version numbers.

```yaml
version: 2.0

common: &common
  working_directory: ~/repo
  steps:
    - checkout
    - restore_cache:
        keys:
          - v2-deps-{{ .Environment.CIRCLE_JOB }}-{{ checksum "setup.py" }}-{{ checksum "tox.ini" }}
          - v2-deps-
    - run:
        name: install dependencies
        command: pip install --user tox
    - run:
        name: run tox
        command: ~/.local/bin/tox
    - run:
        name: upload coverage report
        command: |
           if [[ "$UPLOAD_COVERAGE" != 0 ]]; then
               PATH=$HOME/.local/bin:$PATH
               pip install --user codecov
               coverage xml
               ~/.local/bin/codecov --required -X search gcov pycov -f coverage.xml --flags $CIRCLE_JOB
           fi
    - save_cache:
        paths:
          - .tox
          - ~/.cache/pip
          - ~/.local
          - ./eggs
        key: v2-deps-{{ .Environment.CIRCLE_JOB }}-{{ checksum "setup.py" }}-{{ checksum "tox.ini" }}

jobs:
  lint:
    <<: *common
    docker:
      - image: circleci/python:3.7
        environment:
          - TOXENV=checkqa
          - UPLOAD_COVERAGE=0
  py35dj21:
    <<: *common
    docker:
      - image: circleci/python:3.5
        environment:
          TOXENV=py35-dj21
  py35dj22:
    <<: *common
    docker:
      - image: circleci/python:3.5
        environment:
          TOXENV=py35-dj22
  py36dj21:
    <<: *common
    docker:
      - image: circleci/python:3.6
        environment:
          TOXENV=py36-dj21
  py36dj22:
    <<: *common
    docker:
      - image: circleci/python:3.6
        environment:
          TOXENV=py36-dj22
  py37dj21:
    <<: *common
    docker:
      - image: circleci/python:3.7
        environment:
          TOXENV=py37-dj21
  py37dj22:
    <<: *common
    docker:
      - image: circleci/python:3.7
        environment:
          TOXENV=py37-dj22
          
workflows:
  version: 2
  test:
    jobs:
      - lint
      - py35dj21
      - py35dj22
      - py36dj21
      - py36dj22
      - py37dj21
      - py37dj22
```

### Add CodeCov Support

The coverage.py configs can be consolidated into the `tox.ini` file. The `.coveragerc` file can then be removed, because coverage.py can read from the `tox.ini` file (See: https://coverage.readthedocs.io/en/coverage-4.4.2/config.html). Otherwise, we have some duplicate info within `.coveragerc` and `tox.ini` files.

We would need to ensure that the tox.ini includes any relevant info that is only in the .coveragerc files, specifically, all of the omitted paths. This will primarily involve the `admin.py` path (See `.coveragerc` example below). Note: `branch = true` and `branch = 1` are both Boolean values (See: https://coverage.readthedocs.io/en/v4.5.x/config.html#syntax)

`app` refers to the name of the app

```
[run]
source = pinax
omit = pinax/app/tests/*,pinax/app/admin.py
branch = 1

[report]
omit = pinax/app/tests/*,pinax/app/admin.py
```

### Convert tox.ini
  
Update `tox.ini` files with current test matrix info

This configuration performs testing on Python 3.5, 3.6, and 3.7 alongside Django 2.1, and 2.2. It requires `isort` for automated import sorting and `flake8-quotes` for enforcing double quote standard.

`flake8`, `flake8-quotes`, and `isort` have been updated to most recent versions.

Note the `[isort]` - `known_third_party` section should contain appropriate app names for every application listed in setup.py `install_requires` section. The `tox.ini` example below is appropriate for this snippet from `setup.py`:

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

## App Repo Files

### Files to Include in App Repos

All apps should include:

```
.circleci/config.yml
.gitignore
AUTHORS
CONTRIBUTING.md
LICENSE
Makefile
MANIFEST.in
README.md
runtests.py
setup.cfg
setup.py
tox.ini
```

### makemigrations.py

All apps that have models should include `makemigrations.py`. Double check that they exist and are accurate.

How to run an app's migrations to create database tables:

```python
    $ python manage.py migrate <app>
```

As opposed to how to run a project's migrations:

```python
    $ python manage.py migrate
```

### Update .gitignore

Apps included in the last release should already have an up-to-date .gitignore. If auto-package publish using CircleCI is added, we will need to update the .gitignore accordingly.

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

### Update .coveragerc

See the Add CodeCov Support section.

### Update Makefile

In Makefile and elsewhere, change references of `detox` to `tox` and `tox --parallel`. detox has been merged into tox (tox [parallel mode](https://tox.readthedocs.io/en/latest/example/basic.html#parallel-mode) has replaced detox) (See also: https://github.com/pinax/pinax/issues/143)

In the apps included in the most recent release, references to docs, documentation, and Sphinx should be gone, due to docs having been moved to READMEs. Docs no longer need to be generated via Makefile. This update might not have been made yet in deprecated apps.

## Unit Tests

### Add Tests

A few apps are still missing test coverage.

TODO

### Test URLs

Apps that do not include URLs need not have a test directory ```urls.py``` file or a ```ROOT_URLCONF="pinax.<app>.tests.urls",``` setting in the ```runtests.py``` file.

### Run Tests

Starting with Django 1.10:

```MIDDLEWARE_CLASSES=[]``` becomes ```MIDDLEWARE=[]```

Some apps contain ```MIDDLEWARE``` in runtests.py, some contain```MIDDLEWARE_CLASSES```, and some, nothing at all. What should it be?

How to run the app's tests:

```python
    $ python manage.py runtests.py
```

## Templates

Some apps should have templates and are missing them. Some templates that should be in pinax-templates are still in individual apps. Add or move templates when possible.

If templates are added to pinax-templates, add the standard pinax-templates blurb to the README of the app the templates belong to.

## README.md

### Converting Docs from README.rst to README.md

For apps included in the 18.01 release, README.rst files should have already been converted into README.md files, with the MANIFEST.in reflecting the new file name ending. Docs should have been moved to the READMEs and the READMEs organized into sections as seen in [pinax-announcements README](https://github.com/pinax/pinax-announcements/blob/master/README.md).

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

### README.md Accuracy and Updates

* Check for README ToC deadlinks, README typos, README layout inconsistency
* Verify app name is correct throughout README.md (usually pinax-app)
* Add README.md patches, where needed (Patrick has created these in the past)
* Verify README.md badges are correct (including CircleCi and CodeCov badges), in correct order, and rendering properly (also in setup.py)
* Add/improve features descriptions, if possible (also in setup.py)
* Make any necessary updates to dependencies, support Django/Python versions, and installation/usage
* Update the test support matrix in README.md  (and setup.py; See Supported Versions Matrix Example section)
* If templates have been added to pinax-templates, a standard pinax-templates blurb should have been added to README of the app the templates belong to.
* Make code fencing consistent across README.mds (spacing varies among README.mds); [Code-fence](https://help.github.com/articles/creating-and-highlighting-code-blocks/#syntax-highlighting) all code examples with these common language names: `shell`, `python`, and `django` in order to get syntax highlighting. Use `django` for templates, Github will syntax highlight correctly (See Code Fencing Example section)
* Make change logs more accurate, if needed

Note: I am considering adding a dedicated App Demo section. A link in the README would lead to the exemplary demo the app is included in.

### Supported Versions Matrix Example

```
Django \ Python  | 3.5 | 3.6 | 3.7
---------------- | --- | --- | ---
2.1  |  *  |  *  |  *  
2.2  |  *  |  *  |  *
```

### Code-Fencing Example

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

### `django`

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

## Community

### License

Verify the Pinax repo LICENSE is up-to-date. Most Pinax repos include an MIT License. Some dates could be incorrect at this time, especially for deprecated or non-app repos.

### Contributing

The CONTRIBUTING.md used across all projects/apps is in the process of being updated (See: https://github.com/pinax/pinax/issues/149). 

### Authors

AUTHORS files should be made consistent in style and up-to-date across all projects/apps; Could this be automated? (See: https://github.com/pinax/pinax/issues/148)

### Deprecation

Mark deprecated repos as deprecated, especially in the repo description line.

### Tags

Although not a necessity, tags are nice to have, and already included in some Pinax repos.

Possible tags:

* django-project-template
* python
* django
* pinax

## Documentation, Pinax Starter Projects, and Demos

### Improving Documentation

Apps included in most recent release should all have basic installation instructions. However, Pinax documentation is incomplete. We always have a need for:

* Improved usage docs
* Tutorials

### Improving Pinax Starter Projects and Demos

* Create or improve a Pinax Starter Project
* Create a demo that showcases a Pinax Starter project or app(s)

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

## Special Instructions for Apps Not Included in 18.01

For apps that were included in the 18.01 release, the existing `.circleci/config.yml` will need to be updated to drop/add support. For those that weren't, any existing `.travis.yml` will need to be deleted, a current `.circleci/config.yml` will need to be added to the project base, and the project will need to be enabled in the CircleCI dashboard by a maintainer with access.

Before updating a .gitignore, take a moment to check that you are not removing anything important in the process. Note: pinax-images .gitignore includes additional info.