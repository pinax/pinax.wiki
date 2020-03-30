## Table of Contents

* [Overview of How Pinax Works](#overview-of-how-pinax-works)
  * [Pinax Package Architecture](#pinax-package-architecture)
* [Commands](#commands)
  * [Migrate](#migrate)
  * [Run Unit Tests](#run-unit-tests)
  * [Run Supported Versions Matrix](#run-supported-versions-matrix)
* [Pinax Testing Tools Overview](#pinax-testing-tools-overview)
* [Continuous Integration](#continuous-integration)
* [Code Coverage](#code-coverage)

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

If you are preparing an app for a new release, you might also need to test the supported versions matrix. This can usually be done by running the Makefile.

All apps should include `Makefile`. 

Run the `Makefile`:

```shell
    $ Make
```

## Pinax Testing Tools Overview

<!--
Explainer
## Supported Versions Matrix, Coverage, and Continuous Integration
-->

[tox](https://tox.readthedocs.org) is used to test the supported versions matrix. [detox](https://github.com/tox-dev/detox), a [tox](https://tox.readthedocs.org) plugin used to run tox testenvs in parallel, has been used in Pinax extensively in the past, but will be replaced with [tox parallel mode](https://tox.readthedocs.io/en/latest/example/basic.html#parallel-mode). detox is now an archived project.

[Codecov](https://codecov.io) is used to provide coverage reports. [Coverage](http://coverage.readthedocs.org) is [required to collect coverage metrics](https://github.com/codecov/example-python#how-to-generate-coverage-reports).

[Flake8](http://flake8.pycqa.org) is used to check style and complexity. Flake8 includes [Doc8](https://github.com/PyCQA/doc8) style checker, [pydocstyle](http://www.pydocstyle.org/) docstring style checker, and [McCabe](http://pypi.python.org/pypi/mccabe) complexity checker.

[Flake8 Quotes](https://github.com/zheller/flake8-quotes), a Flake8 extension for quote linting, is used to enforce double quotes. This is a Pinax design choice.

[isort](http://isort.readthedocs.io) is used to programmatically sort imports.

## Continuous Integration

## Code Coverage
