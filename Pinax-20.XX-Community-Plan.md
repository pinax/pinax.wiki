## Table of Contents

* [High Level Community Strategy](#high-level-community-strategy)
  * [Inspiration](#inspiration) 
  * [Clarity, Standardization, and Discoverability](#clarity-standardization-and-discoverability) 
  * [Goals of the Pinax Community Strategy](#goals-of-the-pinax-community-strategy) 
  * [Things to Avoid](#things-to-avoid) 
* [Communication](#communication)
  * [Default Community Health File Repo](#default-community-health-file-repo)
  * [Wiki](#wiki)
  * [README.md](#readmemd) 
  * [Blog Posts](#blog-posts) 
  * [GitHub Popups](#github-popups) 
* [Default Community Health File Repo Files](#default-community-health-file-repo-files)
  * [Organization-Level Default Community Health File Repo Tree](#organization-level-default-community-health-file-repo-tree) 
  * [New SUPPORT.md](#new-supportmd) 
  * [Revised CONTRIBUTING.md](#revised-contributingmd) 
  * [New ISSUE_TEMPLATE/config.yml](#new-issue_templateconfigyml) 
  * [New ISSUE_TEMPLATE/bug_report.md](#new-issue_templatebug_reportmd) 
  * [New ISSUE_TEMPLATE/feature_request.md](#new-issue_templatefeature_requestmd) 
  * [New ISSUE_TEMPLATE/question.md](#new-issue_templatequestionmd) 
  * [New PULL_REQUEST_TEMPLATE.md](#new-pull_request_templatemd) 

## High-Level Community Strategy

### Inspiration

The Pinax Community Strategy was inspired by a talk by Hynek Schlawak entitled [Maintaining a Project When It's Not Your JOb](https://speakerdeck.com/hynek/maintaining-a-python-project-when-its-not-your-job). According to Hynek, ideally, using and contributing to a project should be as straightforward as  possible, so that the maintainer becomes involved as late in the process as possible. Otherwise, a failure as happened in the process.

### Clarity, Standardization, and Discoverability

We strive for clarity, standardization, and discoverability anytime possible. This makes it easier to maintain Pinax, and easier to onboard newcomers.

### Goals of the Pinax Community Strategy

1. Help users find what they need
2. Make contributing as easy as possible
3. Increase engagement

### Things to Avoid

* [Tribal knowledge](https://en.wikipedia.org/wiki/Tribal_knowledge): unwritten knowledge that may be known among members of the "tribe", but unknown to outsiders

## Communication

### Default Community Health File Repo 

A organization-level, default, community health file repo has been created that includes global `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SUPPORT.md`, `ISSUE_TEMPLATE`, and `PULL_REQUEST_TEMPLATE.md` files.

The `CONTRIBUTING.md`, `SUPPORT.md` files in particular are a work in progress.

### Wiki

### README.md

The most important Pinax links will be placed at the top of each Pinax `README.md` in an "Important Links" section, including links to new files in the community health file repo. 

The new "Important Links" section was inspired by an [example](https://speakerdeck.com/hynek/maintaining-a-python-project-when-its-not-your-job?slide=9) from one of Hyenk's projects.

There are two major benefits of doing this:
1. To improve the discoverability of the most important Pinax links
2. To direct contributors to the new, global `CONTRIBUTING.md` (the individual `CONTRIBUTING.md` files in each repo will have been removed)

This `Important Links` Section will tell users and potential contributors where to find:
* Releases
* Global documentation
* App specific documentation
* Support information
* Contributing information
* Current and historical release docs

The `README.md` `Contribute` and `Code of Conduct` sections will be updated so that the links point to the community health file repo files.

### Blog Posts

### GitHub Popups

## Default Community Health File Repo Files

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
README.md
SUPPORT.md
```

### New SUPPORT.md

New `SUPPORT.md`: https://github.com/pinax/.github/blob/master/.github/SUPPORT.md

### Revised CONTRIBUTING.md

New `CONTRIBUTING.md`: https://github.com/pinax/.github/blob/master/CONTRIBUTING.md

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