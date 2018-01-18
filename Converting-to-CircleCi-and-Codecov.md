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

Use the following sample from real projects for CircleCi support. This configuration performs testing on Python v2.7, 3.4, 3.5, and 3.6 alongside Django v1.11, and 2.0. It requires `isort` for automated import sorting and `flake8-quotes` for enforcing double quote standard.

Note the `[isort]` - `known_third_party` section should contain appropriate app names for every application listed in setup.py `install_requires` section. The `tox.ini` example below is appropriate for this snippet from `setup.py`:

```python
# setup.py

setup(
    # other settings
    install_requires=[
        "django-appconf>=1.0.1",
        "django-user-accounts>=2.0.0",
    ],
)
```

```ini
# tox.ini

[flake8]
ignore = E265,E501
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
omit = **/*/conf.py,**/*/tests/*,**/*/migrations/*
branch = true
data_file = .coverage

[coverage:report]
omit = **/*/conf.py,**/*/tests/*,**/*/migrations/*
exclude_lines =
    coverage: omit
show_missing = True

[tox]
envlist =
    checkqa,
    py27-dj{111}
    py34-dj{111,20}
    py35-dj{111,20}
    py36-dj{111,20}

[testenv]
passenv = CI CIRCLECI CIRCLE_*
deps =
    coverage
    codecov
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

```yaml
version: 2.0

common: &common
  working_directory: ~/repo
  steps:
    - checkout
    - restore_cache:
        keys:
          - v2-deps-{{ .Environment.CIRCLE_JOB }}-{{ checksum "setup.py" }}-{{ checksum "tox.ini" }}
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
      - image: circleci/python:3.6
        environment:
          - TOXENV=checkqa
          - UPLOAD_COVERAGE=0
  py27dj111:
    <<: *common
    docker:
      - image: circleci/python:2.7
        environment:
          TOXENV=py27-dj111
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
      - py27dj111
      - py34dj111
      - py34dj20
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

## Update setup.py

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
    :target: https://pypi.python.org/pypi/pinax-app/

\ 

``pinax-app`` is a useful app for the Django web framework.
 
``pinax-app`` does this and that.

Supported Django and Python Versions
------------------------------------

+-----------------+-----+-----+-----+-----+
| Django / Python | 2.7 | 3.4 | 3.5 | 3.6 |
+=================+=====+=====+=====+=====+
|  1.11           |  *  |  *  |  *  |  *  |
+-----------------+-----+-----+-----+-----+
|  2.0            |     |  *  |  *  |  *  |
+-----------------+-----+-----+-----+-----+
"""

setup(
    author="Pinax Team",
    author_email="team@pinaxprojects.com",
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
    ],
    tests_require=[
    ],
    test_suite="runtests.runtests",
    classifiers=[
        "Development Status :: 5 - Production/Stable",
        "Environment :: Web Environment",
        "Framework :: Django",
        "Framework :: Django :: 1.11",
        "Framework :: Django :: 2.0",
        "Intended Audience :: Developers",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
        "Framework :: Django",
        "Framework :: Django :: 1.10",
        "Framework :: Django :: 1.11",
        "Framework :: Django :: 1.8",
        "Framework :: Django :: 2.0",
        "Programming Language :: Python",
        "Programming Language :: Python :: 2",
        "Programming Language :: Python :: 2.7",
        "Programming Language :: Python :: 3",
        "Programming Language :: Python :: 3.4",
        "Programming Language :: Python :: 3.5",
        "Programming Language :: Python :: 3.6",
        "Topic :: Software Development :: Libraries :: Python Modules",
    ],
    zip_safe=False
)
```


## Update README

* Convert README.rst to README.md. If this is required, be sure to update MANIFEST.in to reflect new name.
* *Move all documentation* into README.md.
* Organize README sections as seen in [pinax-announcements README](https://github.com/pinax/pinax-announcements/blob/master/README.md).
* [Code-fence](https://help.github.com/articles/creating-and-highlighting-code-blocks/#syntax-highlighting) all code examples with these common language names: `shell`, `python`, and `django` in order to get syntax highlighting. Use `django` for templates, Github will syntax highlight correctly. Here are some examples:

### `shell`

> \`\`\`shell  
> $ pip install pinax-eventlog  
> \`\`\`  

produces

```shell
$ pip install pinax-eventlog
```

### `python`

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