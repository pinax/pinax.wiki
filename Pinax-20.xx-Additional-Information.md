## Table of Contents

* [Pinax Testing Tools Overview](#pinax-testing-tools-overview)
* [Packaging Reference](#packaging-reference) 
  * [setup.py Checklist](#setuppy-checklist)
* [README.md Reference](#readmemd-reference) 
  * [Standard README.md Table of Contents](#standard-readmemd-table-of-contents) 
  * [README.md Checklist](#readmemd-checklist) 
  * [Code-Fencing Examples](#code-fencing-examples) 
* [Drop Django 2.0 Support in Pinax Starter Projects](#dropping-django-20-support-in-pinax-starter-projects)
* [Default Community Health File Repo](#default-community-health-file-repo)
  * [Organization-Level Default Community Health File Repo Tree](#organization-level-default-community-health-file-repo-tree) 
  * [Revised CONTRIBUTING.md](#revised-contributingmd) 
  * [New ISSUE_TEMPLATE/config.yml](#new-issue_templateconfigyml) 
  * [New ISSUE_TEMPLATE/bug_report.md](#new-issue_templatebug_reportmd) 
  * [New ISSUE_TEMPLATE/feature_request.md](#new-issue_templatefeature_requestmd) 
  * [New ISSUE_TEMPLATE/question.md](#new-issue_templatequestionmd) 
  * [New PULL_REQUEST_TEMPLATE.md](#new-pull_request_templatemd) 
* [Looking Ahead](#looking-ahead)
  * [Remove 'python setup.py test'](#remove-python-setuppy-test)
  * [Convert CircleCI to GitHub Actions Continuous Integration](#convert-circleci-to-github-actions-continuous-integration)
  * [Replace tox with GitHub Actions](#replace-tox-with-github-actions) 
  * [SemVer Bots](#semver-bots) 
  * [Documentation Automation](#documentation-automation) 
  * [Security Policy](#security-policy) 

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

## Packaging Reference

### setup.py Checklist

- [ ] Badges in correct order (including any new/missing one(s)), and rendering properly
- [ ] Correct `setup.py` variables
- [ ] Updated supported versions matrix (Also in `README.md`)
- [ ] Improved features descriptions, if possible (Also in `README.md`)
- [ ] Updated Pinax team email in `setup.py` (team@pinaxproject.com not team@pinaxprojects.com) (See: https://github.com/pinax/pinax/issues/139)
- [ ] If needed, updated classifiers `install_requires` and `tests_require`
- [ ] Updated classifiers

## README.md Reference

### Standard README.md Table of Contents

Table of Contents
* About Pinax
* Important Links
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

<!--
double check example
-->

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

## Default Community Health File Repo 
 
### Organization-Level Default Community Health File Repo Tree
 
The following is a new organization-level, default, community health file repo tree (See: https://github.com/pinax/.github).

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

## Looking Ahead

### Remove 'python setup.py test'

'python setup.py test' will become deprecated. See: https://github.com/pypa/setuptools/issues/1684

### Convert CircleCI to GitHub Actions Continuous Integration

For apps that were included in the 18.01 release, the existing `.circleci/config.yml` will need to be deleted. For those that weren't, any existing `.travis.yml` will need to be deleted

All references to CircleCI throughout the repo will need to be removed, for instance, in the `tox.ini` file.

A `.github/workflows/test.yml` file will need to be added to the repo.

`.github/workflows/test.yml` Example

### Replace tox with GitHub Actions

We will consider replacing CircleCI with GitHub Actions CI.

While it's tempting to go one step further and use GitHub Actions in place of tox as well, Pinax already has a well-established local testing process handled by tox and a `Makefile`. 

Perhaps it's best to leave tox in place and re-evaluate in the future as GitHub Actions tools and examples mature.

If CircleCI is replaced with GitHub Actions CI, any reference to CircleCI needs to be removed.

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

A security policy can be added to an organizational-level, default, community health files repo as a file named `SECURITY.md`. 

Although more detailed than what would be needed for Pinax, check out [Django's security policy](https://docs.djangoproject.com/en/dev/internals/security/) for an example of a thorough, large-scale policy.

(For more info, see: "[Adding a security policy to your repo](https://help.github.com/en/github/managing-security-vulnerabilities/adding-a-security-policy-to-your-repository)")