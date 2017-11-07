Providing guidance for changing from TravisCI to CircleCi.

Also covers updating the test matrix, coverage, import sorting, .gitignore, and README.

# Table of Contents

* [Convert tox.ini](#convert-toxini)
* [Add CircleCi configuration](#add-circleci-configuration)
* [Improve .gitignore](#improve-gitignore) (optional but recommended)
* [Update setup.py](#update-setuppy) (optional but recommended)
* [Update README](#update-readme) (optional but recommended)
* Remove .travis.yml (optional)

## Convert tox.ini

Use the following sample from real projects for CircleCi support. This configuration performs testing on Python v2.7, 3.4, 3.5, and 3.6 alongside Django v1.8, 1.10, 1.11, and 2.0. It requires `isort` for automated import sorting and `flake8-quotes` for enforcing double quote standard.

```
[flake8]
ignore = E265,E501
max-line-length = 100
max-complexity = 10
exclude = pinax/<app>/migrations/*
inline-quotes = double

[isort]
multi_line_output=3
known_django=django
known_third_party=pinax
sections=FUTURE,STDLIB,DJANGO,THIRDPARTY,FIRSTPARTY,LOCALFOLDER
skip_glob=*/pinax/<app>/migrations/*

[coverage:run]
source = pinax
omit = pinax/<app>/conf.py,pinax/<app>/tests/*,pinax/<app>/migrations/*
branch = true
data_file = .coverage

[coverage:report]
omit = pinax/<app>/conf.py,pinax/<app>/tests/*,pinax/<app>/migrations/*
exclude_lines =
    coverage: omit
show_missing = True

[tox]
envlist =
    checkqa,
    py27-dj{18,110,111}
    py34-dj{18,110,111,20}
    py35-dj{18,110,111,20}
    py36-dj{111,20}

[testenv]
passenv = CI CIRCLECI CIRCLE_*
deps =
    coverage
    codecov
    dj18: Django>=1.8,<1.9
    dj110: Django>=1.10,<1.11
    dj111: Django>=1.11,<1.12
    dj20: Django<2.1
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
    flake8 == 3.4.1
    flake8-quotes == 0.11.0
    isort == 4.2.15
```

## Add CircleCi Configuration

Add `.circleci/config.yml` to the project base:

```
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
      - image: circleci/python:3.6.1
        environment:
          - TOXENV=checkqa
          - UPLOAD_COVERAGE=0
  py27dj18:
    <<: *common
    docker:
      - image: circleci/python:2.7
        environment:
          TOXENV=py27-dj18
  py27dj110:
    <<: *common
    docker:
      - image: circleci/python:2.7
        environment:
          TOXENV=py27-dj110
  py27dj111:
    <<: *common
    docker:
      - image: circleci/python:2.7
        environment:
          TOXENV=py27-dj111
  py34dj18:
    <<: *common
    docker:
      - image: circleci/python:3.4
        environment:
          TOXENV=py34-dj18
  py34dj110:
    <<: *common
    docker:
      - image: circleci/python:3.4
        environment:
          TOXENV=py34-dj110
  py34dj111:
    <<: *common
    docker:
      - image: circleci/python:3.4
        environment:
          TOXENV=py34-dj111
  py34dj20:
    <<: *common
    docker:
      - image: circleci/python:3.4
        environment:
          TOXENV=py34-dj20
  py35dj18:
    <<: *common
    docker:
      - image: circleci/python:3.5
        environment:
          TOXENV=py35-dj18
  py35dj110:
    <<: *common
    docker:
      - image: circleci/python:3.5
        environment:
          TOXENV=py35-dj110
  py35dj111:
    <<: *common
    docker:
      - image: circleci/python:3.5
        environment:
          TOXENV=py35-dj111
  py35dj20:
    <<: *common
    docker:
      - image: circleci/python:3.5
        environment:
          TOXENV=py35-dj20
  py36dj111:
    <<: *common
    docker:
      - image: circleci/python:3.6
        environment:
          TOXENV=py36-dj111
  py36dj20:
    <<: *common
    docker:
      - image: circleci/python:3.6
        environment:
          TOXENV=py36-dj20

workflows:
  version: 2
  test:
    jobs:
      - lint
      - py27dj18
      - py27dj110
      - py27dj111
      - py34dj18
      - py34dj110
      - py34dj111
      - py34dj20
      - py35dj18
      - py35dj110
      - py35dj111
      - py35dj20
      - py36dj111
      - py36dj20
```

## Improve .gitignore

Optional but recommended.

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

## Update setup.py

This version of `setup.py` shows common configuration with a markdown-based README. Obviously `name`, `version`, `url`, `package_data`, and `install_requires` are app-specific and should be modified as needed.

Badges are updated for valid target links, although you need to replace `pinax-app` with the name of your updated app.

LONG_DESCRIPTION is reStructured Text format project badges and description, used for display on PyPi.

```
from setuptools import find_packages, setup

LONG_DESCRIPTION = """
.. image:: http://pinaxproject.com/pinax-design/patches/pinax-app.svg
    :target: https://pypi.python.org/pypi/pinax-app/
===================
Pinax Notifications
===================
.. image:: https://img.shields.io/pypi/v/pinax-app.svg
    :target: https://pypi.python.org/pypi/pinax-app/
.. image:: https://img.shields.io/badge/license-MIT-blue.svg
    :target: https://pypi.python.org/pypi/pinax-app/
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
.. image:: http://slack.pinaxproject.com/badge.svg
    :target: http://slack.pinaxproject.com/

``pinax-app`` is a useful app for the Django web framework.
 
``pinax-app`` does this and that.

Features
--------
* Super powers

Supported Django and Python Versions
------------------------------------
* Django 1.8, 1.10, 1.11, and 2.0
* Python 2.7, 3.4, 3.5, and 3.6
"""

setup(
    author="Pinax Team",
    author_email="team@pinaxprojects.com",
    description="<project description> for the Django web framework",
    name="pinax-notifications",
    long_description=LONG_DESCRIPTION,
    version="0.0",
    url="http://github.com/pinax/pinax-app/",
    license="MIT",
    packages=find_packages(),
    package_data={
        "notifications": []
    },
    classifiers=[
        "Development Status :: 5 - Production/Stable",
        "Environment :: Web Environment",
        "Framework :: Django",
        'Framework :: Django :: 1.8',
        'Framework :: Django :: 1.10',
        'Framework :: Django :: 1.11',
        'Framework :: Django :: 2.0',
        "Intended Audience :: Developers",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
        "Programming Language :: Python",
        'Programming Language :: Python :: 2',
        'Programming Language :: Python :: 2.7',
        'Programming Language :: Python :: 3',
        'Programming Language :: Python :: 3.4',
        'Programming Language :: Python :: 3.5',
        'Programming Language :: Python :: 3.6',
        "Topic :: Software Development :: Libraries :: Python Modules",
    ],
    install_requires=[
    ],
    tests_require=[
    ],
    test_suite="runtests.runtests",
    zip_safe=False
)
```


## Update README

* Convert README.rst to README.md. If this is required, be sure to update MANIFEST.in to reflect new name.
* *Move all documentation* into README.
* See [pinax-notifications README](https://github.com/pinax/pinax-notifications/blob/master/README.md) for example layout and content.