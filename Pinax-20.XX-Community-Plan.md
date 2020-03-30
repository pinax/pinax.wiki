## Table of Contents

* [Strategy](#strategy)
* [Default Community Health File Repo](#default-community-health-file-repo)
  * [Organization-Level Default Community Health File Repo Tree](#organization-level-default-community-health-file-repo-tree) 
  * [Revised CONTRIBUTING.md](#revised-contributingmd) 
  * [New ISSUE_TEMPLATE/config.yml](#new-issue_templateconfigyml) 
  * [New ISSUE_TEMPLATE/bug_report.md](#new-issue_templatebug_reportmd) 
  * [New ISSUE_TEMPLATE/feature_request.md](#new-issue_templatefeature_requestmd) 
  * [New ISSUE_TEMPLATE/question.md](#new-issue_templatequestionmd) 
  * [New PULL_REQUEST_TEMPLATE.md](#new-pull_request_templatemd) 

## Strategy

A organization-level, default, community health file repo has been created that includes global `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, and `SUPPORT.md` files, among others.

Inspired by a [Project Information example](https://speakerdeck.com/hynek/maintaining-a-python-project-when-its-not-your-job?slide=9) by Hynek Schlawak, the most important Pinax links will be placed at the top of each Pinax `README.md`. Included will be links to the new files in the community health file repo.

There are two major benefits of doing this:
1. To improve the discoverability of the most important Pinax links
2. To direct contributors to the new, global `CONTRIBUTING.md` (the individual `CONTRIBUTING.md` files in each repo are going to be removed)

The Contribute, Code of Conduct, and Connect with Pinax sections currently at the bottom of Pinax `README.md`s will be moved to the top and/or revised, with some of the info moved to the community health file repo.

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