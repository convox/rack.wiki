The convox team relies on checklists to safely manage and release software.

* Project Management
* Release Management
* Code Maintenance
* System Operations

# Release Checklists

## Multi-PR Release Playbook
- [ ] Make a milestone with 20160819
- [ ] Assign PRs to the milestone
- [ ] Run `bin/milestone-pr 20160819` locally. Needs `git config --global github.token "token_here"`
- [ ] Follow Release Checklist

## Release Playbook
- [ ] Rebase against master
- [ ] Release branch
- [ ] Pass CI
- [ ] Code review
- [ ] Merge into master
- [ ] Release master
- [ ] Pass CI
- [ ] Update dev and testing racks
- [ ] Publish release
- [ ] Release CLI

## Quick CLI Release Playbook
- [ ] Code review
- [ ] Merge into master
- [ ] Release CLI

## CLI Release Playbook
- [ ] Rebase against master
- [ ] Release branch ()
- [ ] Pass CI ()
- [ ] Code review
- [ ] Merge into master
- [ ] Release CLI

# Management Checklists

## GitHub Triage

- [ ] Review [all bugs](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+label%3Abug+). Are they still bugs?
- [ ] Review [all issues with no label](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+no%3Alabel). Are they bugs or enhancements or wontfix?
- [ ] Stretch: Review [all enhancements](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+label%3Aenhancement+). Are they still enhancements or wontfix?
- [ ] Stretch: Review [all issues with no milestone](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+no%3Amilestone+). Sort them into subsystems (dev tools, API, builds) and/or versions (0.9, 1.0, 1.1).