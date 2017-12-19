# Style Guide

## General Wording

Wording matters. If you're not sure, ask! 

All requirements should adhere to [RFC-2119](https://www.ietf.org/rfc/rfc2119.txt) conventions, but in the spirit of agile, understand that epics and stories (issues) are conversation starters and should be discussed within each thread, so these are subject to change. 

Changes in stated requirements **must** be highlighted in the issue discussion thread.

## Coding Styles

To help enforce these practices, Codacy is evaluating this project. While these settings will likely require tweaks, they should provide a basis from which to analyze the codebase.

### Spaces or Tabs

There exists an ongoing debate in nearly every development community for best practices. 

This project uses spaces with the number specified according to this programming language style guide. A [.editorconfig](http://editorconfig.org/) file is included to make this less burdensome on contributors by automatically converting the tab key to the appropriate number of spaces for the code type.

### PHP

All PHP code should PSR-2 styling and conventions for all application code. 

For test code, deviations from PSR-2 are permissible in order to increase the readability of the test. 

A code linter will be employed for automated scanning of application code, it is a best practice to run this yourself as well. Suggestions are welcome for which linter best runs these verifications.

### JavaScript

As with all things in the JavaScript community, this seems an ever-moving target. This project is willing to adopt any preferred convention as long as it is consistent and can be checked with a code linter.

## Git Strategy

### Branching

This project leverages the popular Git-Flow as a general rule. If you're not currently using it, consider [learning more about git flow](https://datasift.github.io/gitflow/IntroducingGitFlow.html).

_tl;dr_ all work is done in feature branches, these merge to develop which branches a release which is then merged back into both develop and master. Hotfixes are based on master and closed on merge to master and develop.

### Installing Git Flow

#### Mac

Like most things, this is made extremely easy by the [homebrew](https://brew.sh/) package manager. Just run `brew install git-flow`. While you're at it, run `brew install git` as well to get a more recent copy of the git program than Apple installs.

#### Unix

Depends on your distribution, but if you're using Linux for development, first off hats off to you, second, you probably don't need my install notes, but finally, you can install through your favorite package manager. On CentOS run `yum install gitflow`, on Debian it's a little tricky but [explained here pretty well](https://github.com/petervanderdoes/gitflow-avh/wiki/Installing-on-Linux,-Unix,-etc.).

#### Windows

I'm sorry that I'm not more familiar with this workflow. I don't develop on the windows platform. I'd recommend considering running a virtual Linux box for doing development or using Docker so these are non-issues, however, you can also [reference this article](https://github.com/nvie/gitflow/wiki/Windows) for a pretty good explaination about the hoops to make it work natively on windows.

#### Advantages

This method ensures that:

- the `master` branch has a tag for each commit layer, which matches production releases exactly
- the `develop` branch holds the latest features ready for testing and quality assurance
- each new feature is broken into a `features/[description]` branch for direct tracing of activities
- new release candidates are built in a `release/[semanticVersion]` branch to do last minute changes before releasing to production
  - version increments
  - dependency lockdown/updates
- hotfixes are supported

With its convenient plugin for Mac and Windows development platforms, even with simple understanding of the CLI concepts, the convention is easy to follow.

### Using Git Flow

To start, run `git flow init -d` to initialize git basics in your repository.

Then to work on a feature run `git flow feature start [myFeatureName]`. Then make your related commits, and finally run `git flow feature finish [myFeatureName]`, which will collapse the feature branch back into develop. To simplify your workflow, please pull the organization's `develop` branch before finishing your feature and pushing your updated develop branch to your fork; then, raise your pull request from your completed feature set to the organization's `develop` branch.


#### Release Conventions

This project follows [Semantic Versioning](https://semver.org/) as a release schema. Release candidates will be announced via Issues, so please watch the project to get the latest updates and all completed features will be included in a release.

### Pull Requests

All PRs

- should follow the style guidelines
- must maintain or increase test coverage
- reference the story/issue they address
- call out any new dependencies added by the PR
- check PR build results and resolve any issues
- be made against the `develop` branch, or explain special circumstances why they are made against another

### Commit messages

Commit messages should reference the story/issue addressed, and must include a brief summary of the change proposed (this should be about 72 characters in length). The summary should be followed by a paragraph description of the change, intent, and explanation of any decisions made as part of the commit. This helps frame the story and lead to more meaningful code review feedback. 

In this vein, a PR should consist of several small commits instead of one large one. _Incremental progress is easier to follow and review and a more natural workflow._

### Merging

An ongoing debate continues in many open source communities around how this is best accomplished. For this organization, all merges _should_ be conducted as `rebase` actions. 

If you're new to rebase-ing or have unanswered questions [this introduction blog post is excellent](https://dev.to/maxwell_dev/the-git-rebase-introduction-i-wish-id-had). This practice maintains the overall revision tree. 

The workflow is slightly more complex, but the long-term benefits make it worth it to learn. Check out [the workflow](https://randyfay.com/content/rebase-workflow-git) here.
