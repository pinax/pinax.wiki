## Table of Contents

* [Looking Ahead](#looking-ahead)
  * [Remove 'python setup.py test'](#remove-python-setuppy-test)
  * [Convert CircleCI to GitHub Actions Continuous Integration](#convert-circleci-to-github-actions-continuous-integration)
  * [Replace tox with a GitHub Action](#replace-tox-with-a-github-action) 
  * [Improve Authors File Automation](#improve-authors-file-automation) 
  * [Auto-Publish to PyPI with a GitHub Action](#auto-publish-to-pypi-with-a-github-action) 
  * [SemVer Bots](#semver-bots) 
  * [Documentation Automation](#documentation-automation) 
  * [Miscellaneous](#miscellaneous) 
  * [Security Policy](#security-policy) 

## Looking Ahead

### Changes That Didn't Make It Into Pinax Release 20.XX

* Add PyPI GitHub Action to automate package publishing
* Add support for [Black](https://github.com/python/black), pending stable release ([Django Technical Board has adopted Black as Django's official formatter](https://twitter.com/andrewgodwin/status/1127027840296177666))

### Add PyPI GitHub Action to Automate Package Publishing

<!--
give example, including pushing to PyPI test instance
-->

Add the official [PyPI Publish GitHub Action](https://github.com/marketplace/actions/pypi-publish) to every Pinax app repo. 

The PyPI username and password or an API token for each app can be stored as encrypted variables in the secrets section of the repo. 

The workflow can also be setup to publish first to the test instance of PyPI, [TestPyPI](https://packaging.python.org/guides/using-testpypi/).

(After implementation, this issue can be closed: "[Auto-publish packages using CircleCI](https://github.com/pinax/pinax/issues/147)")

`.github/workflows/publish.yml` Example

#### New Pinax App Repo File Tree

`.github/workflows/publish.yml` will be added to auto-publish packages. 

```
.circleci/config.yml
.github/workflows/publish.yml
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

#### Publish Helper

A few apps contain a "Publish Helper" in the setup.py; this should be removed in favor of a standard approach across all app repos, perhaps the GitHub Action to auto-publish to PyPI.

```bash
# Publish Helper.
if sys.argv[-1] == 'publish':
    os.system('python setup.py sdist bdist_wheel upload')
    sys.exit()
```

### Remove 'python setup.py test'

'python setup.py test' will become deprecated. See: https://github.com/pypa/setuptools/issues/1684

### Convert CircleCI to GitHub Actions Continuous Integration

For apps that were included in the 18.01 release, the existing `.circleci/config.yml` will need to be deleted. For those that weren't, any existing `.travis.yml` will need to be deleted

All references to CircleCI throughout the repo will need to be removed, for instance, in the `tox.ini` file.

A `.github/workflows/test.yml` file will need to be added to the repo.

`.github/workflows/test.yml` Example

### Replace tox with a GitHub Action

We will consider replacing CircleCI with GitHub Actions CI.

While it's tempting to go one step further and use GitHub Actions in place of tox as well, Pinax already has a well-established local testing process handled by tox and a `Makefile`. 

Perhaps it's best to leave tox in place and re-evaluate in the future as GitHub Actions tools and examples mature.

If CircleCI is replaced with GitHub Actions CI, any reference to CircleCI needs to be removed.

### Improve Authors File Automation

In June 2019, I created an issue about automating adding authors to AUTHORS files in each repo (See: https://github.com/pinax/pinax/issues/148).

Mfon created [a script](https://gist.github.com/mfonism/29c03f780175612eb8efde899e15a246) to manually generate a list of authors to add.

Thea Flowers, who spoke at PyCon 2019 about the topic of AUTHORS file automation, recently reminded me of the [AUTHORS file automation script](https://github.com/pypa/pip/blob/2f9b50c097fa5e655cd2978b682fc79ed2e6295f/tools/automation/release/__init__.py#L49-L80) used by pip and I passed the example on to Mfon. 

Mfon used it to improve upon his original AUTHORS file script. This can be used for next release.

The script is currently run manually. Preferably, the script will eventually run automatically.

### Auto-Publish to PyPI with a GitHub Action

PyPI has a GitHub Action that can be used to auto-publish a package to PyPI or PyPI test instance.

This is something that James is on board with.

### SemVer Bots

Several [Probot](https://probot.github.io/) apps based on the Semantic Versioning specification can be used together to automate the release process. Unfortunately, this suite of apps was written specifically for node.js, but the possibility of creating a Python version has been brought up in a [Probot issue](https://github.com/semantic-release/git/issues/172#issuecomment-557203217).

Several Probot apps of interest:
* [Semantic Pull Requests](https://probot.github.io/apps/semantic-pull-requests/)
* [Semantic Release](https://github.com/semantic-release/semantic-release)
* [Release Drafter](https://probot.github.io/apps/release-drafter/)

### Documentation Automation

(See also issue: "[Automatic site building and deployments with mkdocs](https://github.com/pinax/pinax/issues/137)")

### Miscellaneous

It was suggested by a contributors that the following PyPI [classifer](https://pypi.org/classifiers/) be added to each setup.py (See example: https://github.com/pinax/pinax-notifications/blob/master/setup.py#L90)

```'Programming Language :: Python :: 3 :: Only',```

Is this ```tox``` command in Makefile the best choice?

```bash
tox --parallel--safe-build```
```

Check for ```six``` in Django User Accounts ```tox``` file and other tox files of other projects.

### Security Policy

Pinax does not have a dedicated security plan.

Although it's rare to have a Pinax security issue brought up, it's an important aspect of maintenance. 

A security policy can be added to an organizational-level, default, community health files repo as a file named `SECURITY.md`. 

Although more detailed than what would be needed for Pinax, check out [Django's security policy](https://docs.djangoproject.com/en/dev/internals/security/) for an example of a thorough, large-scale policy.

(For more info, see: "[Adding a security policy to your repo](https://help.github.com/en/github/managing-security-vulnerabilities/adding-a-security-policy-to-your-repository)")